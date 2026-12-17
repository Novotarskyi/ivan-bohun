# Serving blade

Every blade (kozak) runs the same image: the page server, the swarm control
plane, the mask choreography and the splicer. This document covers the serving
side - the TLS servers, the embedded page, the admin plane and the
self-probe. The control plane is
[`23_node_swarm.md`](23_node_swarm.md); the umbrella is
[`20_firmware.md`](20_firmware.md).

![The blade firmware, every component and seam](diagrams/node-firmware-map.svg)

## Listeners

`serve.c` starts three servers on every blade; the splicer
([`23_node_swarm.md`](23_node_swarm.md), splicer) owns the fourth port on
whichever blade wears the mask.

| Port | Reachability | What answers |
|---|---|---|
| backend port (default 8080, `CONFIG_BOHUN_PUBLIC_PORT`) | LAN only, never forwarded | this blade's TLS 1.3 page server - the splicer's relay target |
| 443 | forwarded to the mask | the leader's splicer; TLS terminates on a kozak's backend port, never here |
| 8443 | LAN only, never forwarded | the admin plane, over TLS |
| 80 | forwarded to the mask | 301 to https with a host allowlist; nothing else served |

`CONFIG_BOHUN_BACKEND_PORT` (what the splicer dials) must match
`CONFIG_BOHUN_PUBLIC_PORT` (what the server binds) across the fleet.

## Assets served

One self-contained `assets/personal.html`, embedded in the image at build time
(CMake `EMBED_FILES`) in both brotli and gzip form. Serving it is a memcpy
from flash:

- **Content negotiation** on `Accept-Encoding`; a truncated or absent header
  falls back to gzip, which every client accepts.
- **Memoized ETags** and 304s; short max-age with revalidation, because the
  page changes only on a release.
- `/favicon.ico` in br/gz/identity with a one-week cache; `/og.png`,
  `/llms.txt` and `/robots.txt` static and hard-cached. `robots.txt` asks
  crawlers to leave `/roster` alone.

`GET /` stamps two headers the tooling depends on:

- `X-Bohun-Build` - compile date plus a prefix of the app descriptor's
  ELF SHA. The SHA is computed at link time over the whole image, so it moves
  when anything does; a `__DATE__`/`__TIME__` stamp only moves when the file
  that prints it recompiles, which can call an updated image unchanged.
- `X-Bohun-Page` - a size-and-CRC tag over **both** embedded encodings,
  so a refresh of one encoding cannot read as an unchanged page while clients
  of the other are served stale content.

`tools/deploy.sh` and `tools/fleet_check.sh` read both from each blade's own
backend port - the public port answers from whichever backend the splicer
picked, so it cannot identify a blade.

## Endpoint inventory

| Port | Path | Notes |
|---|---|---|
| backend | `GET /` | the page, br or gz, ETag + 304, build/page stamps |
| | `GET /favicon.ico` | br / gz / identity, 1-week cache |
| | `GET /roster` | live fleet JSON - **no addresses, ever**; cross-origin refused; `no-store` |
| | `GET /temps` | the last 24 h of every member's die temperature in 5-minute buckets (max / min / avg, tenths, `null` = this blade heard nothing), as this blade remembers it (`thermal.c`, the same ring the kobzar draws, in PSRAM); ~25 KB streamed in 1.6 KB chunks; same gates as `/roster` |
| | `GET /og.png`, `/llms.txt`, `/robots.txt` | static, hard-cached |
| 8443 | `POST /ota` | key-gated, fail-closed variant guard, trial on the far side ([`26_ota_deployments.md`](26_ota_deployments.md)) |
| | `GET /roster` | the public view **plus** each node's address, boot cause, heap floors, die temperature, `on_trial` |
| | `POST /reset` | key-gated: zeroes every counter, including the NVS-persisted election tally |
| | `GET /probe` | the self-probe's streak, the count of double closes averted and of half-open handshakes reaped, who holds the TCP pool right now (control blocks by listener: `:443` door, `:8080` TLS, `:80` redirect, `:8443` admin, outbound; how many of them lwIP will not evict; how many are half-open handshakes; then every inbound block with its state, peer and seconds of silence), the splicer's pair table as it is now (pulse age, failed selects, dead-fd pairs, failed accepts, idle trims, every pair with its client, its age and whether it is at rest), and the snapshots of the last two probe failures |
| | `POST /radiotest?mode=N` | key-gated radio drill: 1 every send refused as N1's were on 2026-11-05 (cured by the driver re-init rung), 2 the same surviving the re-init (the reboot rung acts), 3 the driver's TX queue orphaned, 4 the driver's signal 5 lost; 0 clears 1 and 2 |
| | `POST /standby?s=NN` | key-gated failover drill: report not-ready for NN seconds (capped at 300), which moves the mask if this blade holds it |
| | `GET /blackbox` | the flight recorder, newest first |
| | `GET /coredump` | raw panic core, for `espcoredump.py` |
| | `GET /cpu` | per-core idle, per-task CPU share and stack headroom |
| | `GET /refusals` | the refusal sampler: the last 32 refused requests with peer, listener, status, request line and Host - RAM only, newest first. On the mask holder the `:80` peers are the internet itself; peers on the public TLS port are the splicer |
| 80 | `*` | 301 to https; host allowlist and private-literal echo only |

## TLS server

- **TLS 1.3 only.** An mbedTLS quirk makes 1.2 impossible to compile out
  (`MBEDTLS_TLS_ENABLED` force-selects it), so it is starved instead: the
  only compiled 1.2 key exchange demands an RSA server certificate, and the
  server carries only an EC one, so every 1.2 handshake fails.
- **Certificate**: Let's Encrypt (DNS-01), EC P-256, baked into the image;
  renewal is a redeploy.
- **Session tickets on** - a resumed handshake skips the expensive P-256
  exchange, and returning visitors (and every roster poll) benefit. Both
  halves are required: `session_tickets` in the server config **and**
  `CONFIG_ESP_TLS_SERVER_SESSION_TICKETS`. Without the Kconfig half,
  `httpd_ssl_start` fails outright and the blade serves nothing.
- **Pinned to core 1.** WiFi, lwIP, the event loop and the system tasks live
  on core 0; unpinned, the server task lands beside them and fights for the
  core while the other sits idle. The pin does not make serving parallel -
  `esp_http_server` is one task by design.
- **CPU at 240 MHz, octal PSRAM on** (`boards/lilygo.defaults`). The TLS
  handshake is pure CPU - the ESP32-S3 has no ECC accelerator, so P-256 runs
  in software and scales with the clock; SHA/AES/MPI acceleration does not
  help ECDHE. PSRAM lifts the heap floor from tens of KB to megabytes and
  pays for 8 open sockets. Since v25 the TLS record buffers live there too:
  mbedTLS had been pinned to internal SRAM (IDF's default), so every session
  kept its 16 KB in-buffer and 4 KB out-buffer in the ~120 KB that lwIP and
  the servers share - one handshake cost ~37 KB, two crossed the 64 KB amber
  line on every visitor burst, three once left a backend 11.5 KB from an
  allocation failure. The allocator now follows the malloc policy
  (`CONFIG_MBEDTLS_DEFAULT_MEM_ALLOC`): the record buffers land in PSRAM,
  the small ECC allocations that pace the handshake stay internal.
- **`TCP_NODELAY` set before the handshake.** Sender-side Nagle against an
  lwIP peer's 250 ms delayed ACK quantizes every spliced flight; mandatory
  behind the splicer, harmless for direct LAN visitors.
- **Timeouts**: handshake 10 s (behind the splicer a queued handshake spends
  wall clock at near-zero CPU, and killing it mid-flight wastes both the
  visitor and the splice slot; the squat defence lives in the splicer, and
  this port is LAN-only), recv/send 5 s, LRU purge on,
  keep-alive `timeout=5, max=20`. Keep-alive is the big lever: a handshake
  dwarfs serving, so connection reuse multiplies throughput.
- **The admin server** runs 2 sockets and `ctrl_port` offset +2; the port-80
  redirect takes +3. Every httpd instance needs its own control socket - the
  SSL default is already +1, and a collision silently kills the second server
  while everything else looks healthy. The redirect server is capped at 2
  sockets because a redirect is one-shot, and a bigger cap just drains the
  shared lwIP socket pool under scanner traffic.
- **Port 80 must not queue.** `esp_http_server` has no idle timer, and
  without LRU purge it stops watching its listener once every session is
  taken. Two clients that connect to `:80` and say nothing then hold both
  sessions for as long as they like, five more connections sit established in
  the accept queue, and all seven are control blocks lwIP will not evict for
  a newcomer (it gives up TIME_WAIT, LAST_ACK, CLOSING and both FIN_WAITs,
  nothing else). Seven of the pool's 16 gone, on the one port the whole
  internet scans. Measured on a follower: 7 silent connections held 7 blocks
  for all of the 86 s they stayed. The redirect server now runs with LRU
  purge, so its listener is always watched and a newcomer evicts the oldest
  session, and the 301 hangs up after itself (`Connection: close`). The same
  nine connections on the fixed image: all nine taken at once, seven hung up
  on by the server, two blocks held.
- **Half-open handshakes are the other holder, and no server can evict
  them.** A SYN that is never followed by its ACK keeps a block in SYN_RCVD
  and a place in its listener's backlog for 20 s (`TCP_SYN_RCVD_TIMEOUT`, a
  bare define inside lwIP that no option reaches), and the server above
  never sees it. A full backlog drops the next SYN, so real clients connect
  only on a retry, 1 to 6 s late. Read off the leader on 2026-11-10: 17 of
  them on port 80 in 51 s, from 16 addresses of a single /24 that never
  answered, holding 3 to 5 of the pool's 16 blocks around the clock - the
  shape of a spoofed-source SYN stream that uses the blade as a reflector.
  **The half-open reaper** sweeps four times a second on lwIP's own thread
  and judges the oldest half-open of each listener. It is abandoned once it
  has waited 5 s, by which time its SYN-ACK has gone out three times: no
  reset sent, backlog place returned, exactly what lwIP does itself at 20 s.
  That alone was outrun on 2026-11-18, when about 3 SYNs a second per port
  kept both backlogs full with every half-open reaped at 5 s. So there is a
  second rule, for pressure: while half-opens hold more than half of a
  listener's backlog, the oldest goes as soon as it is 1 s old, and the
  stream evicts itself. Never inside the first second, because a real
  handshake completes in one round trip and a burst of real visitors must
  not cost one of them its place. `GET :8443/probe` counts the reaped and
  lists every inbound block with its state and peer.

## Self-probe

![Self-healing: the probe and the breaker](diagrams/self-healing.svg)

Every 7 s the blade makes a non-blocking loopback TCP connect to its own
backend port, with a hard deadline so the probe cannot hang.

The connect draws a TCP control block from the same pool the splicer fills on
purpose, so the probe reads its own errno rather than trusting success alone:
a full pool (`ENOBUFS`/`ENOMEM`/`ENFILE`/`EMFILE`/`EAGAIN`) is **busy**, a
refusal or timeout is **dead**. Only *dead* counts. A leader carrying its full
load would otherwise stand itself down for being popular - which is exactly
what it did, 21 times over 16 days, until this rule went in.

- **Two consecutive dead probes**: the blade reports itself not-serving, leaves
  the election, and every splicer benches it within about 2 s. The flight
  recorder names the path, not just the verdict: both errnos, the relay pairs
  busy, the visitors admitted in the window and the seconds the tcpip thread
  has gone without a beat (`probe dead e=116/116 b=5 a+0 st=0`). Each failure
  also snapshots the PCB census, the pool's holders by listener, and the
  splicer's whole pair table, served by `GET :8443/probe`, because three
  stand-downs read "five pairs busy, nothing admitted" and never said what
  the five were, and the next two said "pool full" without saying whose the
  other blocks were.
- **Busy probes are not failures**: the streak stands still while the pool is
  full, so load can never masquerade as death.
- **A failure while visitors are being admitted is busy, not dead**: the probe
  reads the splicer's accept count across its own window. A listener that
  admitted anyone in those seconds is alive by direct evidence, whatever the
  probe's connect met - congestion at the accept path times out or resets it
  exactly as death would. On 2026-10-23 the leader stood itself down twice,
  each time 13-15 s after a burst had two backends in TLS handshakes at once;
  only a probe that fails with nobody admitted counts now.
- **No probe while the splicer holds the pool**: with seven or more relay pairs
  in flight the probe is skipped outright, because a connect would take the
  last control block and the listener's silent SYN drop would read as a
  timeout - death by another name.
- **The splicer's pulse joins the verdict** (`bohun_probe_pulse`). The connect
  tests this blade's own TLS port, but the public door belongs to the
  splicer. Its relay loop stamps a pulse at the end of every turn, 10 ms
  apart when healthy; a pulse older than 5 s is a dead verdict whatever the
  connect said, and nothing softens it. On 2026-11-09 the leader's splicer
  accepted nobody for two hours behind a probe that kept passing.
- **Six dead probes** (about 42 s of a dead server): a deliberate `abort()`, so
  the coredump names the task the server was stuck in, then reboot.
- Any success clears the count.
- **A 60 s hold-down after standing down**: a blade that just left the election
  stays out for a minute even once probes pass again. The election is
  lowest-id-wins with no stickiness, so without the hold a leader whose pool
  merely drained would reclaim the mask seconds later - two handovers for one
  hiccup.

### The double close

IDF v6.0.2's `esp_http_server` closes a socket twice when a session fails to
open: `httpd_sess_new()` closes it through `httpd_sess_delete()`, returns the
error, and `httpd_accept_conn()` closes the same number again on its way out,
with an error log line between the two. lwIP hands a closed number to the next
`socket()` or `accept()` in any task, so whoever opens a socket inside that
window has it killed by the second close. The self-probe opened such a window
every 7 s on every blade - a connect that hangs up before its TLS hello is a
session that fails to open - and so does every scanner.

Measured on a follower: 0 of 1,078 plain requests to the `:80` server failed
in control, 25 of 948 were killed while failed opens were triggered on
`:8080`. On 2026-11-09 the leader's splicer took a number inside a window; the
second close killed it, `select()` failed on the dead number on every turn
after, and the site was dark for two hours behind a roster that read healthy.
Occupying the dead number with a held connection woke the splicer at once.

Both TLS servers now set a `close_fn` (`sess_close_once`), which
`httpd_sess_delete()` calls instead of `close()`: a session with no transport
context is one whose open failed, and its socket is left to the single close
in `httpd_accept_conn()`; a session with one is a live session ending, closed
here. One close on every path. The hook is pinned to IDF v6.0.2 with a build
error on any other release, because it must go when upstream removes either
close. `GET :8443/probe` counts the double closes averted.

`POST /standby` drives the same not-ready path on demand - the standard way
to rehearse a failover without pulling a plug. The probe is one half of the
self-healing pair; the splicer's circuit breaker
([`23_node_swarm.md`](23_node_swarm.md), splicer) judges the same blade
from the outside, by the bytes that actually come back, because a
self-reported flag can lie.

## Roster

`GET /roster` on the backend port is the site's live fleet table: roles,
status in plain words, served counts, refusal tallies, availability, link
state, die temperature, firmware versions, the balancer's ledger and fleet
latency percentiles. It never carries addresses, MACs or internal ports, and
cross-origin reads are refused. The admin variant on 8443 is the same view
plus each node's address, boot cause, heap floors and trial state - the swarm
already gossips these, so tooling reads them from any one blade instead of
sweeping the subnet.
