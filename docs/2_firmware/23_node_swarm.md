# Swarm control plane

Four blades behave as one immortal server: they gossip over encrypted radio,
elect an otaman, and the winner wears the mask and splices the public port
across the others. The architecture is
[`../SYSTEM_DESIGN.md`](../SYSTEM_DESIGN.md); this document is the
implementation - the identity ledger, the heartbeat, the election, the mask
choreography and the splicer, as they exist in
`firmware/eth/main/{swarm,swarm_identity,mask,splice}.c`.

![The election and the mask](diagrams/election-mask-lifecycle.svg)

## Identity ledger

`swarm_identity.c` is the fleet's single roster of record: eFuse base MAC to
fleet id, name, shortname, DHCP hostname, eligibility and (for witnesses) the
role word. Identity comes from silicon, so there is **one binary per board
type** and the build never knows which physical board it is for. A board whose
MAC is not in the ledger boots, says so on the console, and serves nothing.

The blades are eligible; the observers are witnesses with `eligible=false` -
they hear everything and can win nothing. The ledger also feeds the ESP-NOW
peer table: heartbeats are unicast to ledgered peers only, encrypted per
peer, and the fleet size sits comfortably under ESP-NOW's encrypted-peer
ceiling.

Role words are computed, never configured: the current leader is the
**otaman**, every other eligible blade a **kozak**, and each witness carries
its ledger role (**pysar**, **kobzar**).

## Radio

The control plane is ESP-NOW: encrypted 250-byte frames exchanged by MAC
address on a pinned channel, with no network joined and no wire involved.
PMK/LMK come from the generated `secrets.h`, so a neighbour cannot vote in
the election. The election that decides who owns the wire never rides the
wire it protects - a switch or cable failure cannot split the brain.

Per the concurrency rules in [`20_firmware.md`](20_firmware.md), the
ESP-NOW RX callback only enqueues frames; `swarm_monitor` consumes the queue,
keeps the roster, and runs the election and the mask tick every 200 ms.
`swarm_hb_tx` sends the heartbeat once per second.

The heartbeat is unicast to each peer, and since v26 the driver's verdict on
every delivery is counted: acknowledged, failed, refused by `esp_now_send`
itself, or accepted and never completed. Once per 10 s of wall time the
sender judges itself (`bohun_radio_mute`): sends attempted, none
acknowledged, yet frames still arriving means the receiver, the channel and
the peers are fine and the transmitter is not. On 2026-11-03 N2 went mute
this way for twelve hours: it heard everyone, everyone marked it lost, and
nothing on it could tell, because send results were never read.

What mute means inside the driver is known since 2026-11-05, when N1 went
mute and recorded why: every `esp_now_send` returned
`ESP_ERR_ESPNOW_NO_MEM`. Disassembly of the closed driver places that code
exactly: `mt_send` returns it when `ieee80211_send_action_vendor_spec`
returns `ESP_ERR_NO_MEM`, which its frame constructor does when
`ieee80211_alloc_tx_buf` (through `ic_ebuf_alloc`) has no TX buffer to give.
`esp_wifi_stop/start` did not give the buffers back; a reboot did. The
reason is a missing lock in that IDF release: after the constructor releases
`g_wifi_global_lock`, `ieee80211_post_hmac_tx` appends the frame to the TX
cache queue with no lock, in the sending task, while the WiFi task pops the
same queue under the lock. When the pop of the last frame lands between the
append's two writes, the queue's head stays NULL while its tail points into
a lost frame; every later frame is appended to nothing and its buffer never
returns, until all 32 are gone. `esp_wifi_stop` cannot repair that (it resets
the tail only while frames remain); `esp_wifi_init` can. Espressif fixed it
upstream ("add wifi global lock when posting espnow action frames to hmac"),
not yet for v6.0. Since v33 the radio is built around these facts:

- **The lock.** Every `esp_now_send` runs under `g_wifi_global_lock`, so
  the append and the pop exclude each other - the upstream fix, applied from
  the application. It cannot deadlock: the driver takes the lock
  recursively, `esp_now_send` runs in the caller's task, every `esp_now_*`
  call stays in the heartbeat task (our order is global lock before the
  ESP-NOW lock, the reverse of the stock API's), and the one wait under the
  lock whose releaser could want it - the driver posting signal 5 to its own
  task - is bounded at one tick.
- **Fire and forget, attributed.** Sends do not wait for completions; each
  completion is attributed by its own destination address, and the
  outstanding count (accepted minus completed) shows a stall at a glance.
  v29-v32 waited for every completion, which let each heard-then-dead peer
  stretch the heartbeat round by its retry series (185-440 ms): two to four
  members off for maintenance could have pushed live peers past the 3 s
  loss line.
- **No unicasts into silence.** A peer never heard and never acknowledging
  since our boot gets one discovery frame per 10 heartbeats instead of every
  heartbeat (`bohun_unicast_due`); known peers get every heartbeat for the
  whole boot, and during a member's first 30 s everyone gets everything. The
  ledger's WS, a member with no board behind it, had been sent 95,000
  unanswerable unicasts a day by every member, each holding a TX buffer
  through a 200-440 ms retry series.
- **A ladder, not an abort** (`bohun_radio_ladder`). The first mute window
  re-initialises the WiFi driver (`esp_wifi_deinit` + `esp_wifi_init`, which
  resets the TX queue, the buffer counts and the driver task's signal
  counts), never while a WiFi netif exists, since an observer's OTA window
  created one; a 15 s guard timer reboots the node if that re-init itself
  hangs. The second consecutive mute window reboots cleanly with
  `esp_restart()`, at most twice per power cycle; past that budget the node
  stays out of the election and retries the re-init every minute. A healthy
  window ends the episode.
- **The record names the driver's state.** Before any recovery the verdict
  writes what the driver did with our frames and what state it is in:
  `mute s56 r56 o32 rx52 e12391` (sent, refused, outstanding, heard, last
  refusal) and `drv qW s5=0 use32/32` (TX queue empty `E`, waiting `Q` or
  orphaned `W`; the signal-5 count; the TX pool in use against its limit).
  These reads use layouts private to IDF v6.0.2 and compile out on any other
  release.
- **Live drills.** `POST :8443/radiotest?mode=N` (key-gated): 1 makes every
  send fail as N1's did until the re-init, 2 survives the re-init so the
  reboot rung must act, 3 orphans the driver's own TX queue exactly as the
  race leaves it, 4 kills the driver's signal 5. Modes 3 and 4 reproduce
  N1's signature in the real driver - accepted without completion until the
  32 buffers are spent, then NO_MEM, receive untouched - and the re-init
  cured both on N4 at release, without a reboot.

## Heartbeat

![The heartbeat frame](diagrams/heartbeat-frame.svg)

One packed frame, **132 bytes**, sent at 1 Hz by every member. The frame is
versioned and zero-filled: receivers gate each field group on the version
that introduced it, so a mixed-version fleet mid-rolling-update reads only
what the sender actually said. A `_Static_assert` pins the wire size -
growing a mid-frame array shifts every field after it while the version says
otherwise, so the layout is a compile-time contract: change it, bump the
version and the RX gates together.

| Group | Fields |
|---|---|
| Identity | magic, version, fleet id, sequence, uptime, current address |
| Work | requests served, refusals (split ours/theirs), per-code error tallies, last latency, own p50/p95 |
| Health | link up, serving, reset reason, free + minimum heap, die temperature (a sentinel means unknown - never a plausible zero), lwIP PCB census (active / TIME_WAIT / bound / **listening** - zero listeners means every port is dead) |
| Release | OTA-in-progress flag + percent, firmware version (the variant's `version.txt`; 0 renders as "-") |
| Balancer | the splicer's ledger: backends known and routable, accepted / done / refused / killed / idle-reaped, p50 connect / first-byte / total, p95, benched bitmask |
| Counters | the page's outbound-link click counters |

The `serving` bit is deliberately strict:
`serve_is_ready() && serve_is_real() && mask_has_ip()`. Peers elect on this
bit, so a build with no server must never set it, and a blade between the
mask and a fresh lease has no address - nothing can reach it, so advertising
`serving=1` would put an unreachable blade in the backend pool.

Two side products of the TX loop:

- **The tcpip-thread watchdog.** The PCB census runs on lwIP's tcpip thread;
  if its beat freezes for ~12 s while the link is up and boot has settled,
  the thread is hung and no connection will ever be accepted again - the node
  records the fact and calls `abort()`, because a panic writes every stack
  (including the frozen one) to the coredump partition, and `esp_restart()`
  would record nothing.
- **The radio tail**: a ring of every heartbeat heard - timestamp, sender,
  RSSI, sequence gap - covering the last ~45 s of the fleet's gossip, kept
  for the kobzar's THE RADIO tile.

Consumers: the election, the public `/roster` JSON (which never carries
addresses - the admin variant adds them), and both observers.

## Time beacon

The observers have no wire to any clock, and the kobzar's TEMPERATURE tile
buckets readings by UTC. So the blades - the only members with a route to the
internet - fetch NTP at boot (`esp_netif_sntp`, hourly thereafter) and, every
tenth heartbeat, send a second frame: **16 bytes, magic `ACLT`**, carrying the
sender's clock and uptime. It has its own magic on purpose: an image that
predates it fails the heartbeat's `ACLD` check at the door and never reads a
byte, so the heartbeat stays exactly 132 bytes and a mixed fleet mid-roll
cannot misparse anything. A receiver adopts a beacon only when its own clock
is unset (an ESP32 boots in 1970) or disagrees by more than three seconds -
jitter inside that never moves a bucket edge (`bohun_time_adopt`, host-tested).
Blades adopt too, so a blade whose DNS is unreachable still learns the time
from its peers; the observers never send one.

## Election

Deterministic arithmetic, no consensus protocol: **the lowest fleet id that
is alive on the radio, healthy on the wire, and actually serving leads.**
Every node computes the same answer from the same heartbeats, so there is
nothing to wedge and nothing to time out.

| Parameter | Value |
|---|---|
| Heartbeat period | 1 s |
| Peer declared lost | 3 s of silence |
| Election tick | 200 ms |
| Peer gate | alive, `link_up`, `serving` from its heartbeat |
| Self gate | eligible, `serve_is_real()`, link not lost, `serve_is_ready()` |
| Link grace | 6 s down before a blade is ineligible (a relink takes 1-3 s; 6 s is not a bounce) |

`serve_is_real()` sits in the self gate because a firmware that lacks a
server would otherwise boot, see no link loss (its link was never up),
self-nominate, and claim a mask it cannot honour - the weak-false stub makes
that structurally impossible. A blade that is alive but cannot serve
(booting, probe-failing, on standby) is simply not a candidate.

A **generation counter** increments on every change of reign, is persisted in
NVS, travels in the heartbeat, and feeds the observers' churn and
failover-age views; the kobzar keeps reign records. During a rolling update,
receivers treat a pre-link-field sender as `link_up` rather than letting the
zero-fill mark half the fleet ineligible mid-flight.

## Mask

The public identity is a locally administered virtual MAC that no factory
ever issued, paired with a reserved LAN address that sits outside the DHCP
pool. Both are deployment configuration, defined in exactly one place each -
changing either means one edit.

**Winning:** the new otaman writes the vMAC into its own W5500 (an
`esp_eth_ioctl` SHAR rewrite - the register-level seam the toolchain was
chosen for), applies the mask's static address, and announces with a
gratuitous ARP burst so the switch relearns the port. The visitor sees the
same MAC, same address, same certificate - different silicon. The SHAR
rewrite stops and restarts the PHY, and for the 1-3 s until the static
address is set the claimant holds no IP - so for the first 5 s of a claim its
heartbeat keeps saying `serving` (`bohun_claim_grace`). Without that grace
the peers that just elected it read the blackout as a dead claimant: on
2026-10-23 N3 and N4 each claimed two seconds after N2 and three blades wore
the vMAC inside three seconds. Past the grace the truth shows, so a claimant
whose link never returns is still replaced.

**Losing** is the mirror image, and two hardenings make it invisible:

- **Drain first.** `splice_drain()` closes every in-flight relay pair
  cleanly before the interface drops - they would otherwise die as resets.
- **Lease memory.** Follower identity uses DHCP, and a blade remembers the
  lease it held before taking the mask. On abdication it re-applies that
  lease immediately instead of waiting out a fresh DISCOVER round (the DHCP
  client zeroes the address before asking), so an ex-otaman is reachable -
  and back in the backend pool - the moment it steps down. Discovery is
  retried until a lease lands; an address-less blade never claims to serve.

**Abdication paths**, all converging on the same choreography:

- a lower id comes back healthy (the election is preemptive);
- the link dies under the leader (after the 6 s grace - the election must
  see link loss, or a dead leader keeps the mask);
- `mask_tick` catches the leader wearing the mask while not ready to serve -
  wearing while not ready means drain, abdicate, re-elect, rather than
  reigning over nothing;
- an operator posts `/standby` (the failover drill).

## Splicer

The otaman does not serve pages. `splice.c` is a **layer-4 TCP splicer**: it
accepts on the public port and relays raw bytes to a kozak's LAN-only backend
port. It never terminates TLS and never parses a byte it moves - the
encrypted session runs from the browser straight past it to the blade that
answers.

![Request path](diagrams/balancer-request-path.svg)

Its rules:

- **Least connections, round-robin on ties.**
- **Hard caps instead of queues**: 12 relay pairs total, 4 in flight per
  backend, listen backlog 8. Past the cap it stops accepting and SYNs park
  in the backlog. Idle pairs are reaped after 30 s; a pair whose client has
  said nothing at all since accept is reaped after 8 s, since a browser's
  ClientHello follows its SYN within a round trip - anything slower is a
  scanner hoarding a slot and two control blocks, which is what filled the
  leader's pool and tripped its self-probe.
- **A resting connection gives way when the pool is tight.** A keep-alive
  pair whose backend had the last word holds two control blocks for the
  whole 30 s idle window, out of a pool of 16. On 2026-11-25 one client's
  five resting pairs held ten, a SYN stream on port 80 held five, the
  self-probe took the last, and the leader stood down behind a pool that was
  serving nobody. While fewer than four blocks are free - room for the probe
  and for one visitor - the pair at rest longest is closed once it has
  rested 5 s. That is longer than the page's own 3 s poll, so the connection
  a watching visitor is using never qualifies. A pair whose client is
  waiting for an answer is never trimmed, and with the reserve intact
  nothing is: a resting connection saves its visitor a handshake. Measured
  on a follower: of seven resting pairs exactly one was closed, at 5 s; five
  resting pairs were all left alone; four newcomers arriving past seven
  resting pairs all got in without a SYN retry.
- **The backend table is rebuilt every second** from the gossip roster -
  alive, serving, holding an address. No configuration file names a backend.
- **The circuit breaker judges by measured outcomes only.** The heartbeat's
  `serving` flag is a claim, and a wedged blade can gossip `serving=1` for
  hours - so the splicer benches on the bytes that actually come back. Three
  connections that accept and return nothing bench a backend for 15 s,
  doubling per repeat up to 240 s; a backend with bench history re-benches
  after a single failure; any byte returned clears it completely.
- **The bench shapes backend choice and never refuses a visitor.** If every
  backend is benched, one is picked anyway.
- **Bench state is keyed by node id**, never by table slot - the table is
  rebuilt every second in unstable order, and per-slot state would evaporate
  or be inherited by the wrong blade.
- **A failed `select()` is not transient.** One dead socket number in the sets
  fails it for every pair on every turn. The loop finds the pairs holding a
  dead number and drops them, forgetting the number without closing it - by
  then it may be another task's socket - and records the event. A bare retry
  here is what left the leader accepting nobody for two hours on 2026-11-09.
- **The loop keeps a pulse**, stamped at the end of every turn, and the
  self-probe reads its age: a relay loop that stops turning costs the blade
  the mask within two probes and gets a coredump at six.
- **Solo is the last rung.** With no other backend alive, the otaman splices
  to its own server over loopback. The degradation ladder is N backends,
  then fewer, then one, then solo.

![The failover ladder](diagrams/failover-ladder.svg)

The splicer's ledger - counts, phase medians (accept to backend-connect,
accept to first byte, accept to close) and the benched bitmask - is gossiped
in the heartbeat and rendered by the page and both observers. The total time
is a **connection lifetime**, not a response time: a keep-alive browser holds
one connection across the page, its favicon and every roster poll, and an L4
splicer cannot see request boundaries.

A deliberate stand-down drains relays gracefully, so a handover kills
nothing. A power-pull takes its in-flight relays with it, and the next
request lands on the new otaman.

![Self-healing](diagrams/self-healing.svg)

The breaker is one half of the self-healing pair; the other half is each
blade's own loopback self-probe
([`22_node_serving.md`](22_node_serving.md), self-probe). One judges
from outside by returned bytes, one from inside by connecting to itself, and
neither trusts the other's opinion.
