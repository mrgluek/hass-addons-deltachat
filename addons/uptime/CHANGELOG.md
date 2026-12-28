# Changelog

## 3.4.0

Nodes on 3.3.x and this release work together in both directions; the wire format between bots is unchanged, the database gets one new table (`history_gaps`), no new dependency and no `.env` change. An older version ignores the table. After a rollback and back, the next start takes over the pauses and removed chats as they are then (a resumed pause or a re-added chat is closed at that time). What cannot be known is drawn as up: a pause that began and ended on the older version, and the part before the return of one still running.

### Added
- **`/graph <id>`: a picture of a monitor's last 24 hours and 30 days** (one row per day, UTC), with a caption that gives the percentage, the number of outages and the downtime for both, partial outages over 30 days and why data is missing. `/graph` alone lists the chat's monitors. Same access as `/history`; a monitor of another chat and one that does not exist get the same answer. The picture names the monitor by number only. The caption has the name and no error text; a name that would show the address is left out, as for a monitor added without a name. Drawn with Pillow (already a dependency), about 30 KB. At most once a minute per monitor and 10 per 10 minutes per chat.
- **Periods without data are recorded** (`history_gaps`, kept 90 days), so the graph does not draw them as up: the bot not running (at start, when the last check is more than 5 minutes old), the host without network for a minute or more (written when it comes back), pauses (`/pause`, ended early by `/resume` or a new pause) and chats the bot was removed from. A monitor that was not checked in between (checks skipped on a rate limit, without IPv6 or ICMP or an unreliable TCP stack, a host that slept) is recorded by the first result afterwards: one that comes more than 5 minutes after the one before (longer for a long check interval, the back-off of a monitor down for days, and peer-judged monitors). Shorter skips are not seen. Time before the monitor was added and checks that have not resumed yet are worked out when the picture is drawn. What was paused at the upgrade is recorded; earlier stops and pauses are not, and the caption says so while the picture reaches back that far.

### Load
What runs: nothing new on a timer and no new write per check or per pass. `/graph <id>` runs on request only, in one worker thread of its own: one database connection and 4 SELECTs however many events there are (on top of what every command does: command budget and sender check), no core call except the reply, no network call. The writes: one when the bot starts after a stop, one when the host network comes back, one or two statements inside the existing transaction of `/pause`, `/resume` and of a chat being removed or added back, one more `DELETE` in the daily cleanup, a few statements at start, and one `INSERT` when a monitor is checked again after it was not, inside the transaction that stores that result (at most one per monitor per 5 minutes; after a stop, one per monitor, once).

Storing results, the only periodic path touched, 200 monitors on a development Mac, 3.3.12 code to 3.4.0:

| 200 stored results | before | after |
|---|---|---|
| SELECT / UPDATE / INSERT / COMMIT | 200 / 1000 / 0 / 200 | 200 / 1000 / 0 / 200 |
| CPU, median | 1.7-1.8 ms | 1.9 ms |

A month of a monitor that is skipped and checked again every 6 minutes (7,200 rows) takes 43 ms to draw.

There was no such command before. Measured after, with 200 monitors and 90 days of history (about 120,000 events) on a development Mac:

| `/graph <id>` | 24 events | 1,537 events in 30 days |
|---|---|---|
| Database connections, SELECTs | 1, 4 | 1, 4 |
| CPU per picture, median | 10 ms | 13 ms |
| Picture | 26 KB | 32 KB |

In a `python:3.11-slim` container on the same Mac the worst case takes 18 ms to draw; memory grew by 13 MiB with the first pictures and stayed there over 1,000. A production host was not measured. `tests/test_release_340.py` checks the connection and query count at 10 and at 1,500 events, that no query scans a history table, and that 200 monitors write nothing to `history_gaps` while checked normally and one row each, inside the same transactions, after an hour without results.

## 3.3.12

Nodes on 3.3.11 and this release work together in both directions; the wire format and the database schema are unchanged, and no `.env` change is needed.

**Before rolling a node back below 3.3.12, `/remove` its `tls://` monitors.** An older version keeps them in its database but does not know that they are local-only: it would send them to peers as far as `/peershare` allows, list them on the status page and report them DOWN.

### Added
- **TLS check with a chosen server name:** `/add tls://example.org@192.0.2.1:443 [name]` (IPv6: `tls://example.org@[2001:db8::1]:443`). TCP to the address, TLS handshake with the name as SNI, certificate verified for that name. No DNS lookup, no HTTP request, no application data. The usual retries, alerts and certificate expiry warnings; checked every 15 minutes, the first time within a minute. `/ping` takes the same syntax. The address is validated like that of a TCP target. Older versions refuse the command as an invalid target.
- **Such a monitor is local to the node.** Its address, server name and monitor name are not sent to peers (telemetry, votes, probe requests), sources, other bots (`/sync`) or third parties, whatever `/peershare` and `/alertmode` say, and nothing received from them can create one. This node alone decides UP or DOWN. The public status page omits it and its incidents, also after it is removed (its downtime history is then deleted); an incident shared with other monitors is shown with their state and times only. Logs mask the address and the name. The chat that added it sees it in messages and in its status app.

### Changed
- A monitor with a check interval over a minute gets its first check within a minute instead of waiting for its slot in the interval (for monitors with the default interval of 60 s nothing changes).

### Load
What runs: nothing new on a timer. Per `tls://` monitor one TCP connection and TLS handshake every 900 s (up to three, 30 s apart, when it fails) and one more per hour for the certificate expiry, inside the existing limit of 200 checks at once. No database connection, configuration read or core call is added per monitor; peers are sent nothing about these monitors. `tests/test_release_3312_tls.py` runs 1,000 of them through a telemetry pass, a check pass (at most 10 new database connections for all, no core call, no peer mail), the quorum selection, the status app state and the status page. Measured with 1,000 monitors on a development Mac: 1,000 handshakes against a local server 0.6 s of CPU; a telemetry pass with 8 peers 9 ms, 4 database connections, no mail.

## 3.3.11

Nodes on 3.3.10 and this release work together in both directions; the wire format between bots and the database schema are unchanged, and no `.env` change is needed.

### Fixed
- **Node results are visible again in the status app of big chats.** A status update is at most 60,000 bytes, and every vote was sent with its node name and field names. With 91 monitors and 9 nodes the bot dropped partial outages, incidents, events, latencies, error texts and then the votes themselves, and the app showed "Node details omitted" and no nodes. Status apps of the new format (version 7) get each node name once per update and, per monitor, one status character per node, a latency number and the error text of votes that have one. The app shows the same lines as before; within one update all monitors now list their nodes in the same order (the order the names first appear).
- **Status app (version 7): a vote no longer stays stale after live updates stop.** Deltas are applied to the state that the stored updates add up to, never to a live state. Before, a vote that changed while live updates were on and changed back before the next mail stayed wrong until the next full snapshot.
- **Status app (version 7): a send that raised an error may still have gone out,** so the next update is then a full snapshot.
- A status app instance that was replaced while someone opened it with live updates on no longer gets frames in a form it cannot read.

### Changed
- A new status app instance is version 7. **No app is re-posted at deploy:** instances at version 5 or 6 keep receiving the same payload as before, and a chat gets the new form and the app fixes when its app is next re-posted (after 7 days or 500 updates). Until then a big chat still shows no nodes.
- **Deltas of version 7 leave out events, incidents and partial outages that did not change** since the previous update; the app keeps the ones it holds. Without this most of a delta was that unchanged journal data.
- In the new format, when an update still does not fit: partial outages, incidents and events go first, then latencies and error texts, then monitor URLs (and names are cut to 80 characters), and node statuses last. Older instances keep the old order.
- Realtime frames use the form of the app instance they go to. Deltas of a version 7 instance carry the node names of their own monitors, and the app expands them on receipt, so a node added or removed between two updates cannot shift the others.
- Rollback to 3.3.10: it does not know version 7 and posts a new app in each such chat once.

### Load
What runs: nothing new on a timer. Per status update built, one pass over the votes already in memory, and per update sent to a version 7 app a hash of each of the three journal lists. No database connection, configuration read or RPC call per monitor or node. A joined realtime channel reads its app version once (and, for version 7, the chat's current app id once); a failed send to a version 7 app writes one configuration value.

Measured with `python -m tools.loadbench.release3311` (stub RPC, development Mac, 100 updates, realistic names, some failing monitors, incidents with monitor names, partial outages, events), 3.3.10 form (version 6) to version 7. "Status" updates flip 1-3 monitors; "busy" ones also change 5 node votes, and every 4th adds an incident, a partial outage and an event:

| | 91 monitors x 9 nodes | 200 x 10 |
|---|---|---|
| First snapshot | 15,182 B (no nodes, incidents, events or partial outages) to 26,668 B (nothing omitted) | 33,053 to 51,740 B, the same |
| Median delta, status | 716 to 816 B | 721 to 852 B |
| Median delta, busy | 718 to 2,722 B | 721 to 2,563 B |
| Bytes per 100 updates, status | 143,694 to 212,113 | 233,258 to 340,313 |
| Bytes per 100 updates, busy | 145,156 to 532,851 | 234,744 to 605,807 |
| CPU per update, status | 23.6 to 5.9 ms | 53.9 to 12.7 ms |
| CPU per update, busy | 24.7 to 6.2 ms | 55.2 to 18.7 ms |
| CPU of encoding one snapshot | 1.11 to 0.41 ms | 2.65 to 0.96 ms |

Members store more than before because the updates now carry what was cut: at 500 busy updates a day in the 91 x 9 chat about 2.7 MB a day per member, against 0.7 MB. CPU falls because the old form was trimmed step by step, encoding the whole state again after each step. With 200 x 10 and more than about one vote in ten down, a snapshot reaches the limit again and drops partial outages, then incidents and events, and keeps the votes.

## 3.3.10

Nodes on 3.3.9 and this release work together in both directions; the wire format and the database schema are unchanged, and no `.env` change is needed.

### Added
- **TCP self-test.** On some hosts (a container VM with a userspace network stack) an outgoing connect succeeds at once to any address, so plain TCP port checks reported dead targets as UP. The node now connects to one address of each documentation range (192.0.2.1, 198.51.100.1, 203.0.113.1, port 443) and, at the same moment, to 1.1.1.1, 8.8.8.8 and 9.9.9.9; when two or more documentation addresses accept, it does not judge `host:port` targets: ⚪ in `/ping`, `skip` in votes, batch answers and peer telemetry (also for this node's own TCP monitors), one WARNING per change. It recovers by itself when none accepts and a public address does. A pass where no public address answers (no network, or not up yet) proves nothing: the verdict stays and the pass is repeated after 30 s. A refused or timed out connect to a documentation address is the normal case, so a firewall does not trigger it. HTTP(S), SMTP, IMAPS and certificate checks need a reply from the server and keep running; ping has its own self-test.
- **While a node abstains, the peers decide its TCP monitors in quorum chats.** A monitor that a peer reports DOWN, or that is already in alert, is put to the vote with no result of this node. Two or more peer votes decide as usual; a single one can end an alert but starts none; without any the monitor keeps its state. Monitors in chats without quorum alerting, or with no peer that can check them, keep their last state and do **not** alert on this node.
- **Host outage check:** where connects succeed to any address, a resolver must also answer a DNS query before the host counts as online. A network that answers port 53 itself (a router that redirects DNS) still satisfies it, as it satisfied the connect.
- `TCP_RELIABLE=0` forces the abstain, `TCP_RELIABLE=1` checks TCP ports without the self-test.
- `WEB_HOST`: the address the status page server listens on (default `0.0.0.0`, as before), for a native install that should listen on `127.0.0.1` only.

### Fixed
- `/add` and `/sync` no longer accept `https://example.org` and `https://example.org/` in one chat as two monitors: an HTTP(S) URL with an empty path and the same URL with `/` count as one target (same scheme, host, port and query). A trailing slash after a path (`/a` and `/a/`), `http` and `https`, and other target types stay as before. `/remove`, `/keyword`, `/pause` and `/resume` find a monitor by either form, also when the URL has a query. Stored URLs are not changed, and existing duplicates are not deleted: `/remove <id>` removes the extra one.
- **Ping on macOS without Docker:** echoes carried identifier 0, with which concurrent checks can lose replies. The identifier is now random and never 0 (Linux replaces it anyway).
- **Ping through the `ping` binary on macOS:** its `-W` takes milliseconds, so the fallback waited 2 ms for each reply instead of 2 s.
- `/ping` of a target this node does not check for another reason than IPv6 or Yggdrasil (ping or TCP not reliable, no way to ping) no longer says "no IPv6 connectivity here".

### Load
What runs: no new timer. The TCP self-test is one pass of 6 connects for the whole node, started by a TCP port check or the host outage check at most once per 12 minutes (30 s after a pass that proved nothing), whatever the number of targets; callers wait for it only while there is no verdict (up to 3 s on a healthy host), later passes run in the background. No database, configuration or RPC call per target is added. While the node abstains, TCP targets are not connected to at all, and peers are asked only for monitors in alert or reported DOWN, at the usual revote steps. `tests/test_release_3310_tcp.py` runs 1,000 TCP targets twice and asserts 6 self-test connects in total, and 1,000 quiet monitors of an abstaining node with no database connection or peer request.

## 3.3.9

Nodes on 3.3.8 and this release work together in both directions; the wire format and the database schema are unchanged, and no `.env` change is needed. Upgrading deletes nothing more than before.

### Added
- **Wide cleanup of hidden service messages, counting only until you turn it on.** The core reads its whole message table after every message, and hidden service rows (edit and delete requests, reactions, status update carriers, hidden commands) stayed there for 30 days. `/hiddentrim wide [off|dry|on]` (config key `hidden_trim_wide`) covers all hidden service messages older than a day, the bot's own and incoming ones. The default is `dry`: every ten minutes the log says how many it would delete (own, incoming, large carriers among them) next to the count of the existing rule, and nothing is deleted. `on` deletes them, irreversibly. The setting is separate from `/hiddentrim`, so a node that has `on` there does not delete more after the upgrade; `/hiddentrim off` stops both; `/hiddentrim dry` does not stop a wide rule that is `on`, and the reply says so.
- Kept by the wide rule: visible messages; drafts, and messages being prepared, pending or still in the core's send queue (so an edit that has not left yet is not cancelled); messages not fully downloaded; webxdc apps; info and device messages; special chats; anything whose sent or received time is less than a day old; and every id the bot refers to (status apps, status lines, open incidents, peer channel apps, old status apps waiting to be retired). If the core's send queue table is not found, the wide rule does nothing. Nothing later reads a deleted row for the features the bot uses: the core applies edits, deletion requests, reactions and status updates when they arrive, the status app's updates are stored with the app itself, and peer state is in the bot's database.

### Changed
- **One shared TLS context** for the SMTP, IMAPS, certificate expiry and block checks (rebuilt once a day; a context that loaded no CA certificate is not kept). Before, every such check read the system CA store again, on the event loop. Certificate and host name verification are unchanged.
- **Ping** tries the unprivileged ICMP datagram socket first and the raw socket (`aioping`) second, and remembers the method that got a reply. A series without any reply is tried with the other method too, unless it used the remembered one.

### Fixed
- `tools/loadbench`: the `scheduler_tick` and `startup` scenarios failed on a missing RPC stub. A test runs both now.

### Load
What runs: no new timer. The hidden trim stays one pass per 10 minutes on a worker thread: one read-only connection to the core database, one query over the message table for the wide rule (counts in `dry`, at most 500 ids in `on`; in `dry` the existing rule runs its own query as before), a fixed number of reads from the bot database, and in `on` at most 10 `delete_messages` calls of 50. Nothing is read, queried or called per row. `tests/test_release_339.py` runs it over 14,000 hidden rows and asserts these bounds.

Measured in the project's image (Python 3.11, OpenSSL 3.5, Linux on a laptop VM), CPU before and after:
- TLS context per SMTP, IMAPS, certificate or block check: 3.1 ms to under 0.001 ms.
- Ping check (5 echoes, loopback): 6.8 to 2.6 ms alone, 3.3 to 0.8 ms with 4 at once, 1.4 to 0.35 ms with 20 at once.
- Hidden trim pass over 38,750 messages (12,150 of them eligible for the wide rule): 5.6 ms before; 15.8 ms in the default `dry` (both rules), 5.5 ms with the wide rule `on` (not counting the deletions in the core). So about 10 ms of CPU more every 10 minutes until the wide rule is turned on.

## 3.3.8

Nodes on 3.3.7 and this release work together in both directions; the wire format and the database schema are unchanged, and no `.env` change is needed.

### Changed
- **Core pin raised from `deltachat-rpc-server` 2.71.0 to 2.73.0** (pin only; `deltachat2` 0.10.0 stays). Core 2.73 migrates the database (two columns added); a rollback to 2.71 works on the migrated directory. Back up the account directory first.
- **Command limits.** All non-admin senders together may run 60 commands a minute (`COMMANDS_PER_MINUTE_TOTAL`), one person over all chats 40 (`COMMANDS_PER_SENDER_PER_MINUTE`; the limit of 30 per chat stays). People are told apart by key fingerprint, not contact. `/ping` is limited to 8 a minute per person, by key fingerprint, over all chats (`PINGS_PER_SENDER_PER_MINUTE`). Admins are exempt.
- **Outgoing queue.** After two command replies or live edits, a waiting peer or telemetry message goes next, so a busy chat cannot hold votes back until they expire. Alerts still go first.
- **Status app.** Realtime frames have a budget per app message; the bot answers with at most one state and one pong per 3 seconds. A state dated more than an hour ahead of the device no longer replaces or outlasts a current one.
- **Targets.** Numeric spellings of an address (`2130706433`, `127.1`, `0x7f000001`) and IPv6 scope ids (`%…`) are refused.
- **`/remove` and `/pause`** match a URL, host or name only where it is mentioned whole, not as a part of a longer one. A pause lasts at most 365 days, and the reply says when a duration was capped.
- **Limits.** The admin is exempt from `MAX_MONITORS_TOTAL`.
- **`/sync`** data in a message posted under someone else's name (bridges) is ignored. Page titles cannot spell protocol markers.
- **QR images** are built once and limited to 60 requests a minute per client.
- The admin is told which key was bound to a peer that was added by address.

### Deployment
- The database and the core directory are readable by the bot's user only (`umask 077`, `chmod`).
- `docker-compose.yml`: `no-new-privileges`, unused capabilities dropped. `.git`, `.env.local` and logs are kept out of the image.
- `update.sh` retries a release whose build failed, instead of reporting success on the next run: it compares with the last commit that was built (`.deployed_commit`). The first run after this update builds once more, from cache.
- `update.sh` reads `.env.local` as data (`MONITOR_URL`, `UPDATE_REF`, `UPDATE_ALLOWED_SIGNERS`) instead of running it. With `UPDATE_ALLOWED_SIGNERS` set it deploys only signed releases.
- CI actions and the notification image are pinned; workflow permissions are narrowed.

### Added (off by default)
- `BLOCKED_ADDRESSES`, `INITADMIN_REQUIRE_CODE`, `UPDATE_ALLOWED_SIGNERS`; `docker-compose.yml` now passes `ADMIN_DC_EMAIL` and `ADMIN_DC_FINGERPRINT` from `.env`.

### Load
No new timer and no change to the check loop beyond one pattern match per target URL (5.3 to 5.7 ms of CPU for 1,500 targets). Measured on a laptop, 200 chats with the status app, 1,500 monitors, before and after:
- 100 `hello` frames for one app: 900 connections, 100 sends, 31 ms CPU to 0, 0, 0.5 ms (inside the 3-second gap after the first answer).
- 100 `ping` frames: 400 connections, 100 sends, 9 ms to 0, 0, 0.4 ms.
- 100 frames for unknown apps: 40,100 connections, 195 ms to 0, 0.8 ms. The map of app messages is one statement, read at most once per 2 to 10 seconds.
- 50 sends with 1,916 jobs waiting: 0.1 to 0.4 ms of CPU; 0 to 16 of 16 waiting peer jobs sent.
- A text match over 300 monitors of a chat: 1.7 to 1.8 ms.
- Every non-admin command reads the sender's key once more for its budget (one core call), and `/ping` once more again.

## 3.3.7

### Changed
- **Peer and sync mail parsing.** A frame is read by its outer markers; a `/sync` reply keeps its header and list in front of the block. The format on the wire is the same, so nodes on 3.3.6 and older work with this one in both directions. No new settings, database changes or calls per message; parsing before the handler takes 0.5 µs for an ordinary message (was 1.6) and 18 µs for a 150 KB telemetry mail (was 166), measured on a laptop.

## 3.3.6

### Changed
- **Core pin raised from `deltachat-rpc-server` 2.66.0 to 2.71.0** (`requirements.txt`, used by the Dockerfile and CI; there are no hashes and no other place that pins the core). 3.3.5 already reads the fields 2.71 removed (`show_padlock`, `is_encrypted`, `is_key_contact`) with a safe default, so this release changes only the pin.
  - **Checked on the real 2.71.0 wheel.** The full test suite (including `test_rpc_methods`, which checks every `rpc.<method>` the bot calls against the core's OpenRPC schema) and a smoke run of the server with a throwaway account: `get_contact` and `get_basic_chat_info` carry none of the removed keys, `_is_key_contact` and `_peer_rt_chat_is_private` give the right answer on those payloads.
  - **Rollout.** Core 2.71 migrates old address-only chats on the first start with the new binary: back up the account directory first. A rollback to 2.66 works at database level, but renamed chats stay renamed.

## 3.3.5

### Fixed
- **Ready for chatmail core 2.71, still works on 2.66.** Core 2.71 removed the JSON-RPC fields `Message.show_padlock`, `BasicChat.is_encrypted`, `FullChat.is_encrypted` and `Contact.is_key_contact` (it delivers only end-to-end encrypted messages and has only key contacts). The bot read them with the default "no", so on 2.71 every peer message would have been dropped as unencrypted, realtime peer channels would never have started and the admin contact lookup would have skipped every contact. A missing field now means "yes" and only an explicit `false` means "no": `_msg_encrypted()` for `show_padlock`, `_is_key_contact()` for `is_key_contact`, and `is_encrypted is not False` for the private peer chat check. On 2.66-2.70 the fields are present and nothing changes. The core pin is not changed in this release.
- `Mailinglist` stays in the group-type lists as a plain string, so a core without that chat type is not a problem.
- Tests: `tests/test_core_271_compat.py` runs real `deltachat2` payloads with and without the removed keys (6 of 8 checks fail on 3.3.4).

## 3.3.4

### Fixed
- **False DOWN on every ping target on a node whose ICMP is broken but is not Docker Desktop** (a Mac under Kiri, a Docker-like Linux VM whose kernel string has no `linuxkit`): echoes via the datagram socket and via `ping` got 100% loss to 1.1.1.1, 8.8.8.8 and 9.9.9.9 while TCP, HTTP and DNS worked, and about 25 ping targets went DOWN every 5 minutes. The node now tests ICMP itself: one pass over the three anchors (2 echoes each, and a TCP connect to port 443 of the same anchors). If no anchor answers by ICMP but TCP works, ping is marked unreliable and the node abstains on ping targets (⚪, no vote), like Docker Desktop. If the network is down altogether the result is "unknown" and the previous state stays.
  - **When.** The first ping check of a run waits for the first pass; later passes start in the background every 12 minutes (`ICMP_SELFTEST_INTERVAL`) and re-enable ping as soon as an echo is answered. The pass is per node, not per target: 150 ping targets still cost one pass of at most 3 echo series and 3 connects per interval (tested).
  - **Log.** One WARNING on each state change (ICMP found broken, ICMP back).
  - **Settings.** `PING_ON_DOCKER_DESKTOP=1` still forces ping on (no self-test). New `PING_RELIABLE=0` forces the node to abstain on ping targets whatever the tests say.
- The abstain reason shown for ping is now "Ping not reliable on this node (ICMP replies do not arrive)".

## 3.3.3

### Added
- **Yggdrasil targets (200::/7) are checked only by nodes that have the overlay.** Targets such as `201:ffff:e518:7af1:c905:eb92:c0de:7777` (ping), `[201:ffff:…]:443` (TCP) and `http://[201:ffff:…]/` already parsed and passed the address filter; the whole path was reviewed (parse, `/add`, `/ping`, TCP, ICMP, HTTP, smtp, imaps, DNS cache and pinning, display) and nothing mangled them. What was missing is who may be asked. New setting `YGG_ENABLED` (default `0`, set by hand on a node that really has a route into Yggdrasil): only such a node announces the new peer capability `ygg_check`.
  - **Outgoing.** A target that only Yggdrasil reaches (an address in 200::/7, or a name whose last known DNS answer holds only such addresses) is sent, in votes, batch checks, `/ping` cross-checks and telemetry, only to peers that announce `ygg_check`; the peer sample of a vote always includes them. Without such a peer nobody is asked and this node decides alone, as with fewer than two voters: no "peers also down" from nodes that cannot have checked it, and no stability penalty for peers that were never asked. Metrics for such a target from a peer without the capability are not stored as votes.
  - **Incoming.** A node without `YGG_ENABLED` that is asked anyway (an older peer, a mirrored target, a monitor of its own) does not touch the network: the answer is "not checked" (`skip`, "Yggdrasil not available on this node"), shown as ⚪ in `/ping` and `/add` warns about it. A name with ordinary addresses next to a Yggdrasil one is checked over the ordinary ones.
- `/gping` refuses a Yggdrasil address with its own reason (Globalping's probes are not on the overlay) instead of the general "only public addresses".

### Fixed
- **An IPv6 address written in an `http(s)://` URL was connected to without the route check**: aiohttp does not ask the resolver for a literal address, so on a node without IPv6 `http://[2a00::1]/` was reported DOWN ("Connect call failed") instead of skipped like ping and TCP. The check (and every redirect hop to a literal address) now asks the same question as the resolver does.

### Audit fixes (Gemini Neon security and load review of the PR, each verified by a test that fails on the first 3.3.3 commit)
- A retry that finds the target is Yggdrasil-only on a node without `YGG_ENABLED` (attempt 1 timed out in DNS) no longer ends as DOWN: the check stops as "not checked".
- `/add http://[200::/7 address]/` no longer fetches the page title on a node without `YGG_ENABLED` (the address in the URL skipped the resolver's guard).
- A HEAD whose redirect points at an address this node cannot use is not repeated as GET on every check (one request, not two).
- A single cross-check answer is filed under the target this node asked about, not the url in the answer, and not at all from a peer that lacks `ygg_check` for a Yggdrasil target; the answer is no longer validated with a DNS lookup on the receiving thread.
- Quorum: a monitor that no live peer can check (Yggdrasil, smtp, imaps) is decided by this node alone, as with no peers, instead of waiting for a vote nobody can answer; `_peer_cross_check_allowed` asks the same.
- `/ping -6 name` of a dual-stack name whose IPv6 addresses are all Yggdrasil is treated as a Yggdrasil target; `-4` never is. The answer classification is stored when the DNS answer is cached (a bounded table that evicts the oldest name, not all), so telemetry, votes and incoming metrics do no address parsing and take no lock.
- A peer that was added to a vote only because it has `ygg_check` (outside the 7-peer sample) is sent the Yggdrasil targets only, not the whole batch. A skipped Yggdrasil probe target already stored as `skip` is not written again every minute.
- Not changed: capabilities are still kept in memory per address like every other capability (lost at a restart until the next announcement, which only means a Yggdrasil target is decided locally meanwhile); a name that has not been resolved yet in this process is judged as not Yggdrasil, so it can reach a peer without the overlay once, and that peer abstains.
- `docker-compose.yml` passes `YGG_ENABLED` (default 0).

### Load
Nothing new runs on a timer and no loop gained a database call, DNS query or socket: the capability test is a memory lookup per target (the address text, or one read of the DNS cache) and runs where `_peer_can_check` already ran for smtp/imaps. `YGG_ENABLED` only adds a string to the announced capabilities. `tests/test_release_333.py` runs 1,350 targets x 8 peers through it with the database, `getaddrinfo` and the route probe replaced by functions that fail the test. The literal-address check in HTTP is one UDP `connect()` (no packet) per check of a target that is an IPv6 literal, as ping and TCP already did.

## 3.3.2

### Fixed
- **A relay that only this node cannot reach is no longer answered to a source as one local "up" vote.** 3.3.0 said so plainly: for a relay that this node fails while its peers reach it, the answer was `up` with `voters: 1` and one region, this node, saying `up`, although this node's own check had failed. A Bouncer that needs two voters never accepted it. Cause: a monitor that the quorum overrules is stored `up` / `up` (or `up` / `degraded` while a partial outage is open); the answer read its stored votes only for a monitor that is not healthy, so these rows were treated as healthy ones.
  - **Rule.** For a row that is `up` or `degraded` by quorum, when this node's own latest measurement of the target (`peer_measurements`, written with the check in the same transaction) is not `up` and is as fresh as the row (written by the same check), the answer is composed from the stored votes exactly as for a monitor in alert. The verdict stays the stored `alert_state`. A monitor whose local check succeeded is still one local vote (`voters: 1`), as before.
  - **Voters** are the entries with a voting status (`up`, `degraded`, `down`): a masked or abstaining vote (this node is marked unstable) is never counted and is shown as `unknown` with its text. Relay failing alone on a node that is not marked unstable (partial outage, `degraded`): 9 voters (this node `down`, 8 peers `up`). On a node marked unstable (5+ targets failing alone): `up`, 8 voters, this node `unknown`. At most 9 regions per check, this node first. The response was run through the Bouncer parser (`verdict.py`, v2.59.0: `validate_response`, `decide_host`): accepted, `up`/`degraded` with `voters >= 2` both with and without `VERDICT_SAME_NETWORK`.
  - **Never a verdict that its only region contradicts.** An `up` or `degraded` answer that is read from stored votes needs two or more voting entries; otherwise the check says `unknown` (`no_data`). This covers the transient `status: down` with `alert_state: up` (3.3.0 answered `up` with one region `down`), which exists for at most one check cycle (a restart between the two writes of a check, or a regular check of a monitor in alert that waits for the next vote tick). A monitor that is down by quorum keeps its `down` answer even with one vote (fail-safe, as before).
  - **How old the votes can be, and what that means.** The votes stored with a check are the peers' answers of the last vote, reused between votes. Case A (partial outage): a monitor in alert re-votes on the vote grid, steps 120 / 300 / 600 s; the 600 s step is rounded up to a multiple of 600, so once after each change of decision (the first quarter hour of a partial outage) two votes can be 900 s apart, and 600 s apart after that. Case B (node marked unstable): at most 300 s (`LONE_FAILURE_REVOTE_STEPS`; a peer's DOWN report ends it earlier). After a relay dies for everyone, the next vote turns the monitor `down` in the same check; until then the answer is the old one. Measured with the real check path on a simulated clock (deaths tried every 60 s over a steady state and every 30 s over the first 20 minutes of an outage, 8 peers), last `up` or `degraded` answer after the death: **case A: up to 879 s (60 s monitor, a death in the first quarter hour) and 549 s in steady state; 459 s / 549 s at 300 s; case B: 329 s at 60 s and 404 s at 300 s.** The tests bound case A at 935 s (900 s plus a vote that is waited for) and case B at one step plus the freshness limit (560 s / 960 s). **In plain words: a real outage of a relay that is blocked for this node can still be answered `degraded` for up to about 15 minutes after the relay dies (case A) or about 5-7 minutes (case B); a source that gets this answer keeps the relay quiet until its next failing cycle.** Case A was answered from its votes (9 voters) on 3.3.0 already with the same window; 3.3.2 adds the window only for case B, which 3.3.0 answered with a single local vote.
  - **After a restart** a monitor in partial outage keeps the votes of the last process until the first grid vote of the new process (up to one 120 s tick); its restamped `last_checked` made them look current, and 3.3.0 answered `degraded` from them (for a relay that died during the downtime: up to 100 s of wrong answers in the test). Now such a monitor has no answer (`unknown`) until a vote has run in this process, a lookup in the memory that already holds the vote cache (`_source_vote_seen`): no query, no write. Case B is not affected (it votes at the first failed check after a start).
- **Freshness of a failing monitor that is up by quorum.** The limit for an `up` or `degraded` answer stays twice the interval plus 60 s (180 s at the 60 s default) for a healthy monitor. A monitor that the quorum overrules (`up`/`up`, case B) while its own check fails retries, so it takes longer between two stored results (up to two retries 30 s apart, each attempt up to the 30 s check deadline, the scheduler's slot slack and the vote), so with a 60 s interval it was `unknown` part of the time with slow-failing targets (17% of the time with 30 s attempts). For such a monitor the limit is now `max(2 * interval + 60, interval + failed-check window)`, derived from `CHECK_RETRIES`, `CHECK_RETRY_GAP`, `HTTP_TOTAL_DEADLINE`, the DNS timeouts and the vote waits (the same constants the check code uses), at most 300 s for a 60 s monitor and never more than a 300 s monitor gets (660 s): 260 s for tcp, smtp, imaps and http monitors and 197 s for ping at a 60 s interval. A monitor in alert (`degraded`, `down`, case A) does not retry and keeps `2 * interval + 60`. `/add` has no interval option, so the monitors are all 60 s.
- `SOURCE_LOCAL_FAIL_VOTES` (default on; `.env.example`, `docker-compose.yml`, README): off gives the 3.3.0 answers and statement exactly. `CHECK_RETRIES`, `CHECK_RETRY_GAP`, `DNS_QUERY_TIMEOUT` and `DNS_QUERY_TRIES` name the values the retry loop and the DNS resolver already used (2, 30 s, 3 s, 2): no behaviour change. README: the sentence about the down backoff hiding "up by quorum" answers is removed; it never applied to these relays, because a monitor that the quorum overrules is stored `up`, and the backoff only slows a monitor stored `down`.

### Load
Nothing new runs on a timer and nothing is added to the check loop: the change is in how one request is answered. Per request: the same one connection and the same two SELECTs as on 3.3.0 (the settings and one chunk of monitors); this node's own measurement is joined in the monitor statement (a primary-key probe per matched row, at most about 300 rows per request), no write, no probe, no peer mail, no core call beyond 3.3.0's. Production size: about 1,300 monitors, 8 peers, 1-2 sources, a request at most every 30 minutes per source (12 an hour at most).
Generated data (1,000 monitors in 60 chats, 150 relays x 3 monitors, 8 peers, 10 of the 50 asked relays failing only on this node; `python -m tools.loadbench.sources_bench`, median of 300 calls), 3.3.0 -> 3.3.2:
- One request, 50 hosts x 3 checks: 1.50 -> 1.87 ms CPU (flag off 1.52 ms; the 10 relays that fail alone now read their 9 votes), 1 -> 1 connection, 0 writes, 0 probes, 0 peer mails, 51 -> 51 core calls cold (2 -> 2 warm), response 24.5 -> 31.1 KB (the votes of those relays; the cap is 128 KB). With the flag off: 1.51 ms and 24.5 KB. The relays that fail alone: `up`, `voters` 1 -> 8.
- An ordinary incoming message, group chat 0.013 -> 0.011 ms, greeted 1:1 chat 0.017 -> 0.017 ms (1 read), a verified peer's batch answer 0.036 -> 0.036 ms: unchanged, same reads and core calls.
- The check loop (`tools.loadbench.run`, 1,000 monitors, 8 peers; the same fixture): `record_check_results` 1,000 calls, 1,000 writer transactions, 0.047 -> 0.044 s; `quorum_votes` 108 connections, 35 RPC calls and mails, 0.117 -> 0.100 s; `_peer_cross_check_allowed` 1,000 connections both; `peer_metrics_in` 25 connections both. Unchanged (CPU differences are noise).
- Scale tests (`tests/test_source_fail_votes.py`, 1,050 monitors, 150 relays x 3 monitors failing only here, 50 hosts x 3 checks): 1 connection, 2 SELECTs, 0 writes, 0 probes, 0 peer sends, the same as the flag-off statement of 3.3.0, and the restart guard is a dictionary lookup per row; the naive per-row twin (one connection and one query per matched row for the measurement) uses over 100 connections and statements and breaks the bound.
- `tests/test_source_lone_reality.py` drives the real check path (`check_group_task`, quorum, alert state, database) with 8 fake peers and the scheduler's due rules on a simulated clock for cases A and B at 60 s and 300 s: what is stored after each check, the checks and votes an hour (unchanged over 1, 7 and 14 days, because a monitor that the quorum overrules is stored `up` and is never slowed by the down backoff): case A, 6 votes an hour at the 600 s step (48 checks at 60 s, 12 at 300 s); case B, 11 votes an hour at 60 s, 9 at 300 s (lone-failure back-off). No change to votes or checks: no extra peer traffic.

## 3.3.1

### Changed
- **`/gping` is answered by one node per chat.** In a group that holds two or more Uptime nodes every node used to answer and spend its own budget. Now only one does, chosen without any new peer message or network call: each node computes the same choice from its own peer table and the chat's member list.
  - **Rule:** the candidates are this node and the peers that are members of the chat, run 3.2.0 or newer (the peer table's `version`), are not marked offline and have no vote pause (in memory); the candidate with the lowest key fingerprint answers. The others send nothing (no reply, no reaction, no "another node answers") and spend no budget. The sender must still be this node's admin (a non-admin gets the same "admin only" reply as before).
  - **`/gping@<name> …`** (existing `@` suffix: address, local part, node name or a prefix of one) is answered by the named node and only by it: the others never see the command.
  - **Degraded cases, always on the side of answering:** a 1:1 chat, or no other node in the chat: this node answers as before. A peer older than 3.3.1 (3.2.x, 3.3.0) answers whatever it sees, so when it has the lowest key the new nodes stay silent (one answer), and when it has not the chosen new node answers too (two answers, never none). A peer on 3.1 or older, or with no version in the table, cannot answer `/gping` and is not a candidate. A peer marked offline or paused for votes is skipped and the next lowest key answers. Anything unknown (member list or a key unreadable, a peer with no stored key) means this node answers. Peers are assumed to share this node's admin (it paired them); a peer with a different admin is not told apart, so if the chosen node stays silent, use `/gping@<name>`.
  - **Cost per command:** two core calls (chat members, then their addresses) and one read of the peer list, however many peers there are; none in a 1:1 chat; no database connection, config read or call per peer. The own key comes from the existing per-process cache.
  - Help text and README updated. Tests (`tests/test_release_331.py`): fake chats of 2 and 8 nodes, each node running the real choice on its own view (exactly one answers, any key order), `@name` through the real parser wrapper, the degraded cases, and a bound of 2 core calls, 1 read and 1 key lookup with 8 peers.

## 3.3.0

### Added
- **Sources: a bound Bouncer bot can ask this node for relay verdicts.** New module `sources.py`; protocol `v: 1`, capability `verdict1` (no `crosscheck`: nothing is probed and no peer is asked). Own marker family `[UPTIME_SRC_HELLO|HELLO_ACK|VERDICT_REQ|VERDICT_RESP]`, own tables `sources` and `source_invites`, own one-time tokens (valid 1 h). A source never becomes a peer and a peer key never becomes a source: the tokens are in a different table, the bind checks the `peers` table in the same transaction (a peer or an existing source does not spend the token), and a peer HELLO from a source key is refused.
  - `/invitesource` (admin, encrypted 1:1 chat) prints `/addsource <link> token=<token> <name>` for the Bouncer. `/sources` lists name, key (last 8 digits), address, bound date, last request, requests in the last hour, version and capabilities. `/rmsource <name|key>` removes one; later messages are ignored and nothing is sent. The admin gets one line when a source is linked and one (at most a day) when a bound chat sends with another key. `SOURCES_ENABLED=0` drops source frames silently and `/invitesource` says it is disabled (`.env.example`, `docker-compose.yml`).
  - **Auth**, in this order: size of the text (8 KB) before anything is parsed; the sender's key must be readable and the message encrypted; the key must be a bound source (bound on `SRC_HELLO` from the key of the SecureJoin contact, never learned from a later message, never re-bound: another key in a bound chat is dropped); only then `json.loads`. Then `v`, `req_id` (hex, 16-64), `ts` within 300 s, `answer_by`, host and check limits, the rate window, the replay memory. A bound source repeating its HELLO gets the ACK again (at most once in 10 minutes) without touching the token or the row.
  - **Answer from monitors only.** A host is mapped to its monitors (`smtp25` = `smtp://h`, `smtps465` = `smtp://h:465`, `tcp587` = `h:587`, `tcp443` = `h:443`, `imaps993` = `imaps://h` first, then `h:993`, compared case-insensitively). One monitor read on one connection, one `/peershare` filter for all rows (scope `none`: no monitor is used), no probe, no peer mail, no network call. The check verdict is the monitor's stored quorum state (`alert_state`; an UP-by-quorum monitor that is locally DOWN says `up` with the votes), regions come from `last_votes` only while the monitor is not healthy (they carry no timestamp), a healthy monitor is one local vote (`voters: 1`). A monitor in maintenance, paused, never checked, or not checked for 2 intervals + 60 s says nothing. With several usable monitors for one target the worst `alert_state` answers (down > degraded > up) and the freshest data gives the age. A monitor is stale after twice its interval plus 60 s; for a monitor that is down by quorum the interval is the one it is really checked at (the down backoff, `effective_check_interval`), so a relay down for days still answers `down`. A relay that this node itself cannot reach for more than a day is checked less often (the existing down backoff: every 5 min after 1 day, 15 min after 7 days, 1 h after 14 days), so its "up by quorum" answer can be older than the freshness limit (twice the configured interval plus 60 s) and is then reported as `unknown` (`no_data`). Only a monitor that is down by quorum keeps its answer for the longer, backed-off interval (a stale `down` is fail-safe). The age of an answer is the age of the row that gives the verdict. A host or check without a usable monitor is `unknown`, `basis: none`, `note: no_data`. Check ids outside the five known ones are never echoed (host `note: unsupported_check`); an echoed refused host is plain text of at most 253 characters. Hosts that are not lowercase LDH relay domains (IP literals, ports, schemes, one-label names, `localhost`, `.local`, `.internal`, `.lan`) are refused in place (`refused`, `bad_target`) before any query; a response always has one result per requested host in the same order. Node names and errors are reduced to `[A-Za-z0-9 ._:()-]`, errors to 60 characters, regions to 9 per check; the response stays under 128 KB (regions are dropped past 100 KB, verdicts stay). `crosscheck: true` and `local` in a request are ignored.
  - **Limits**, all in memory and bounded: 12 requests an hour per source (the 13th gets `rate_limited` with `retry_after`; at most 3 such answers an hour, one `stale` answer per 10 minutes); a repeated `req_id` (600 s) does no new work; its cached answer is re-sent at most every 5 s, and a source has ONE re-send budget over all its ids (6 a minute, 20 an hour), the first answer at reply priority and every re-send at peer priority, under the same outbox key; 30 frames a minute per source chat, 6 a minute per chat that is no source, and 30 key lookups a minute in total for such chats, taken only by frames that are encrypted and in a 1:1 chat (junk cannot block a pairing; 30 encrypted stranger chats in one minute can still delay one by a minute); at most 32 cached answers. The answer is one mail (`PRIO_REPLY`, `expires_in` = time to `answer_by`, at most 300 s). A message is a source frame only when its text STARTS with `[UPTIME_SRC_<KIND>]`, contains no `[UPTIME_PEER_` marker and is in a 1:1 chat, and only with `SOURCES_ENABLED` on: text that merely contains the marker (an error string or a URL inside a peer frame, a group message) is handled exactly as on 3.2.x, and with the flag off the dispatch is 3.2.x for every message. An unknown peer HELLO costs what it cost on 3.2.x (the source-key test uses the sources in memory, after the token check). A bot's mail arrives with `is_bot`: the dispatcher (`NewMessage(is_bot=None)`) is reached, tested through the real `deltachat2` event filter. A message from a bound source chat that is no valid frame gets no greeting, help or any other reply.
- **`dc_fingerprint.py` synced with the Bouncer copy** (finding F7): the encryption info is split on `\n` only, so a contact name with U+2028, U+0085 or `\x1c`-`\x1e` can no longer cut its own block or forge a fingerprint line. The Bouncer's two tests are ported; the peer paths pass unchanged.

### Load
Generated data: 1,000 monitors (150 relays with imaps/smtps/587 monitors, 550 other) in 60 chats, 8 peers; `python -m tools.loadbench.sources_bench`; CPU is the median of 500 calls.
- **An ordinary incoming message through `on_new_message`:** 3.2.1 and 3.3.0 are the same: group chat 0.009 ms, 0 database reads, 2 core calls; greeted 1:1 chat 0.014 / 0.015 ms, 1 read, 2 core calls; no send. A verified peer's `CHECK_BATCH_RESP` (marker in the error text) reaches its handler, 0.028 -> 0.031 ms, 1 read, 2-3 core calls. The new branch is one substring test (`[UPTIME_SRC_`), one `match` at the start of the text only for messages that have it, and, for a message that is not a frame, one lookup of the bound source chats in memory (read once at start; any change to the table drops it).
- **One request, 50 hosts x 3 checks:** 1.34 ms CPU, 1 database connection (one query for the monitors and the two settings it needs), 0 writes, 1 reply mail of 24 KB, 0 probes, 0 peer mails; core calls: 1 to read the sender's key plus at most one membership call per distinct chat (51 with a cold membership cache over 50 chats; 2 with the 10-minute cache warm). Per request there is no connection, config read, core call or network call per host or check. A request of only invalid hosts does no work at all. A source asks at most 12 times an hour.
- **The regular check loop with no source traffic is unchanged** (`tools.loadbench.run`, same fixture, 3.2.1 -> 3.3.0): `record_checks` 2 -> 2 connections, 2,600 -> 2,600 writes (178 -> 183 ms CPU, noise); `quorum_votes` 1,221 -> 1,221 connections, 35 -> 35 RPC calls and mails (135 -> 163 ms, noise); `peer_metrics_in` 25 -> 25 connections (15.1 -> 14.1 ms). The `scheduler_tick` scenario fails with `incomplete RPC stub: get_info` on 3.2.1 and on 3.3.0 alike.
- **Scale tests** (`tests/test_source_scale.py`, 1,050 monitors, 50 hosts x 3 checks, scope `admin` over 20 chats with a cold membership cache): at most 1 reader connection and 2 connections or transactions in all, at most one core call per distinct chat, 0 probes, 0 peer sends, response under 128 KB, the 13th request in an hour `rate_limited` without monitor work, a replayed `req_id` without any read. Each bound is also run against a naive per-host twin (a query and a filter per host and check, a probe for what has no monitor, uncapped regions, no limiter), which breaks all of them.

## 3.2.1

### Fixed
- **A target that fails only on this node while the quorum overrules it no longer starts a vote to all peers on every failed check.** A node whose network path to some targets broke (and was marked unstable) kept 21 targets failing locally while every peer reached them. Such a target is never in alert, so each failed check (about every 3 minutes: the interval, two retries and the timeouts) started a fresh vote: about 340 votes and 170 extra vote rounds an hour, 5 mails each, and the same number of answers for each peer, for a day (de2, 12-03 to 12-04: vote mail 250 to 1,100-1,500 an hour, about 5.8 points of a core). The code path (`newly_failing` with `fresh=True`) is the one from 2.16.0; 3.1.1 and 3.1.2 did not change it.
  - After a vote that overruled this node (decision UP, the monitors stay UP), the next failed checks reuse its answers: for `LONE_FAILURE_REVOTE_STEPS` = 120 s after the vote, then 300 s, and the 300 s step is kept while the target stays overruled. With a check cycle of 175 s that is a vote every second check (350 s) instead of every check. The state is in memory, one entry per failing target, dropped when the monitor list no longer has the target.
  - **Starts over at once** (the next failed check votes as before) on a local success, when the quorum no longer overrules the failure (a peer says down, the decision is not UP) and when the voting setup changes (`quorum_generation`: alert mode, share scope, peers). A target that is not in a back-off (a new failure, or one the peers also see down) votes at once and reaches DOWN in the same check, as before. Targets in alert (DEGRADED/DOWN) keep their own 2/5/10 minute grid votes. Votes still stop at the DEGRADED confirmation rule: only an overruled failure with the raw decision UP is reused.
  - **What a real outage costs:** a target that fails locally and was overruled, and then also begins failing for the peers, is voted at the first failed check after a peer's DOWN report for it arrives (the report, in the telemetry, ends the back-off; no new I/O, `_peer_suspects` is read), so the delay over 3.1.2 is the telemetry lag. If no report comes, it is decided at the first failed check after the current step has ended: up to 300 s later than before, 300 s plus one check cycle in all (the answers older than the step are never reused). Without a back-off nothing changes. Known behaviour: a change of the voting setup (`quorum_generation`) forgets every back-off, so the next failed check of each target votes again; and the reused answers carry the latencies of the vote they came from.
  - **No change on the wire:** the asking node only. Requests and answers are the same `CHECK_BATCH_REQ`/`CHECK_BATCH_RESP`; peers on 3.0.9 to 3.2.0 answer as before, and a node on 3.2.1 next to older ones works as always. A node asks fewer times; the older peers keep their own behaviour.
  - Simulated hour (`tests/test_release_321.py`, real check path, quorum and database on a fake clock; 150 targets, 8 peers all answering UP, 21 targets failing only on this node, check cycle 175 s): vote asks an hour **435 -> 231** (21 per target -> 11; mails at one target per round and 8 peers: 3,480 -> 1,848, an upper bound: ask batching can merge targets); CPU per check pass unchanged (1.6 ms with the votes mocked), the saving is the work of the votes themselves (about 1.2 core-seconds per round on the host, measured by division on 12-03/04). A step of 300 s gives at most ~13 asks per target and hour in any cycle.

## 3.2.0

### Added
- **`imaps://host[:port]` monitors (default port 993).** TLS from the first byte with SNI and a verified certificate, then the IMAP greeting (`* OK` or `* PREAUTH`), then a best-effort `a1 CAPABILITY` and `a2 LOGOUT` (a server that skips them is still UP; the session ends cleanly in its log). Failures say why: `IMAP: greeting '* BYE ...'`, `SSL: ...`, refused, timeout. Latency is measured from the start to the greeting and the certificate; the best-effort goodbye is not in it and is capped at the time left before the check's deadline, so it can never turn a good greeting into a timeout (the `smtp://` QUIT still has that pattern; not changed here). Certificate expiry is tracked and alerted like `https://` and `smtp://` (`has_tls_certificate`, the hourly `check_ssl_expiry`). A failed check gets the same block hint as HTTPS (`SNI block?`, `DNS spoofing?` through `blockcheck.diagnose_cached`; not when the server answered with a bad greeting). `/ping`, `/add`, `/help`, `/probeignore` (`*:993`) and the web status page know the type.
- **Peer capability `imaps_check`** (announced in `OWN_PEER_CAPS`, like `smtp_check`). A peer without it is not sent `imaps://` cross-check requests (single and batched) or telemetry entries for such targets, and an `imaps` entry in its telemetry is not stored or counted as a vote. Older peers drop an unknown type as invalid anyway; no wire or schema change otherwise. The filter also applies to `smtp://` entries: capabilities are kept in memory only, so after a restart a peer gets no `smtp://` or `imaps://` telemetry entries until its first message that carries its capabilities.
- **`/gping [from <place>[,<place>...]] [limit N] <target>` (admin only).** One Globalping measurement (new module `globalping.py`, API read from the official OpenAPI spec): `host` ping, `host:port` TCP ping (`protocol: TCP`), `https://...` HEAD, `dns host [type]` from the probes' own resolvers, `trace host[:port]` MTR (with a port: over TCP to it). One reply line per probe with country, city, ASN, network, result and latency; DNS replies say when probes got different answers. Default places `RU, DE, NL, US`, one probe each. Only public targets: literal addresses and every address a name resolves to (resolved off the event loop) must be public, or the command is refused before any call; an unresolvable name passes only for `dns`, and only when the resolver answered NXDOMAIN or no records, never after a timeout or SERVFAIL. Typographic quotes around place names work. `GLOBALPING_TOKEN` (optional, only in the `Authorization` header, never logged) and `GLOBALPING_BUDGET_PER_HOUR` (default 200 tests, an in-memory sliding hour; the API gives 250 anonymous, 500 with a token) are passed through `docker-compose.yml`; `.env.example` is new. An HTTP 429 shows a clear message and pauses further commands for the time the API gave.

### Load
- `/gping`: per command exactly one `POST /v1/measurements` and polls of `GET /v1/measurements/{id}` with a pause of at least 1 s after each answer, until finished or about 30 s (40 s for `trace`): at most 20 GETs, normally 2-5. One HTTPS session per command; no call per probe, place or address; one `getaddrinfo` for the guard; no database or config access (the budget is a deque in memory). At most two commands wait at once. Nothing runs on a timer.
- `imaps://`: runs on the existing check timer, one connection per target and check, as `smtp://` does. No database connection, config read or RPC is added per item (`test_check_adds_no_database_or_config_access`); the hourly certificate check is one more handshake per `imaps://` target per hour, like `smtp://`.

## 3.1.2

### Changed
- **Status apps: big chats now really get fewer mails.** 3.1.1 applied the 300 s interval to chats with 30+ monitors, but a sample of both hosts (36 min, the 90- and 68-monitor chats with fewer than 10 members) showed 19 of 24 sends were *urgent*, and urgent replaces the interval by 0. A "big chat" is one with **10+ members or 30+ monitors** (`status_chat_is_large`, a live session or not). The changes:
  1. **A status flip is not urgent.** The check-result writer no longer bumps `webxdc_dirty` on a flip to or from `down` (13-28 bumps an hour on the day's average, three flapping monitors per host). `webxdc_dirty` is read only by the status app audit and delivery; nothing else depended on it. A flip still changes the hashed state and goes out with the next non-urgent update (60 s in a small chat, 300 s in a big one). One config upsert and one SELECT fewer per flip. In a small chat with a live session a flip that never becomes a confirmed incident therefore also waits for the live interval (1800 s); a confirmed incident start and end stay urgent there.
  2. **In a big chat only a confirmed incident start and a monitor edit (add, remove, rename, change, pause, resume) skip the interval**, and not the floor: `URGENT_FLOOR` = 120 s since the last send. incident end, partial outage start and end wait for the next update (5 minutes). Small chats keep every incident and journal event urgent, without a floor, live session or not. A second config counter `webxdc_urgent:<chat>` is moved only by those two causes (the `journal_*` triggers and `add_chat_event` for `incident_start`); `webxdc_urgent_seen:<chat>` is what the last attempt started from. Both are read in the audit's one batched read (`_STATUS_PUSH_KEYS`). **The milder rule (every journal event urgent in a big chat, floor kept) is `BIG_CHAT_URGENT_ONLY_FOR_NEW_INCIDENTS = False` in `bot.py`.**
  3. **The status-line edit has a list of its own and a gap.** It no longer adds an entry to `webxdc_updates:<chat>` (which made 6-7 app updates an hour look like 12-14 attempts). The edits are timestamps in `webxdc_line_edits:<chat>`, written only when an edit is attempted and read in the audit's batched read. The entries of both lists together are bound by the chat's hourly cap (30, or 12 with 10+ members; an urgent app send and the line edit that goes with it have the cap of 30, every other line edit the plain cap), and reaching it logs the once-an-hour warning. In a **big chat** the line is edited at most every `LINE_EDIT_GAP` = 900 s, except together with an urgent send (confirmed incident start, monitor edit), which takes its line edit along at once. A **small chat** edits the line with every app update. A line that was not edited (gap, failure, restart, the cap) is edited on its own once its gap has passed (the app interval in a small chat): one attempt, counted in the same bound; the audit looks at it again when the gap ends, not every pass.
  4. Cap values and the once-an-hour warning are unchanged. An urgent attempt that fails is retried after the interval, as in 3.1.1.
- **What users of big chats see later than before:** a confirmed incident start shows up to 120 s after the previous send (not at once; the line follows it at once); every other change, a flip or recovery, an incident end, a partial outage start or end shows up to 300 s later in the app and up to 15 minutes later in the pinned line (before: within 30 s). Small chats are unchanged except that a flip alone waits for the 60 s interval (1800 s with a live session, until it becomes a confirmed incident).

Load, simulated hour (real writers, journal functions, `push_status_apps`, `_deliver_status_app`, `_update_status_line`; 90 monitors, 7 nodes, a vote change a minute, 28 flips an hour: one monitor 90 s down / 110 s up for 20 minutes, two slower ones, and a monitor in partial outage 2 of every 5 minutes; `report_full` and `report_partial` as given). Mails an hour, app + line = total:

| case | 3.1.1 | f70d984 (PR head before this fix) | 3.1.2 |
|---|---|---|---|
| 3 members (cap 30), `report_full` 5 | 16 + 14 = 30 | 12 + 11 = 23 | 12 + 4 = **16** |
| 3 members, `report_full` 2 | 16 + 14 = 30 | 14 + 13 = 27 | 14 + 6 = **20** |
| 3 members, `report_full` 0 | 16 + 14 = 30 (cap, warning) | 20 + 19 = 39 | 18 + 12 = **30** (cap, warning) |
| 12 members (cap 12), `report_full` 5 | 16 + 14 = 30 | 12 + 11 = 23 | 9 + 3 = **12** (at the cap, warning) |
| 12 members, `report_full` 2 | 16 + 14 = 30 | 13 + 12 = 25 | 10 + 5 = **15** |
| 12 members, `report_full` 0 | 16 + 14 = 30 | 17 + 16 = 33 | 14 + 12 = **26** |
| milder rule, 3 members, `report_full` 0 | 16 + 14 = 30 | 30 + 29 = 59 | 21 + 9 = **30** (cap, warning) |
| second large chat (53 monitors, 12 members, a change every 9 min) | 6 + 6 = 12 (2 warnings) | 7 + 7 = 14 | 7 + 3 = **10** (no warning) |

The 3.1.1 rows are held at 30 by the cap (its true rate is higher). The bound of 16 is met where a vote change a minute (12 app mails an hour at 300 s) plus the line is all there is. It is not met when flaps become confirmed incidents: each confirmed start is urgent by design and comes on top of those 12 (14 flaps an hour confirm at `report_full` 0, about 8 at 2), and a chat with 12 members passes its cap of 12 only through urgent sends (the cap of 30) and the line edits that go with them. Shortest gap between app mails: 300 s non-urgent, 120 s urgent (3.1.1: 30 s). Per 30 s pass in the simulation: 10.5-13.1 connections and 1.5-1.9 core calls (3.1.1: 17.2 and 2.0). 200 status app chats, steady pass: 2 connections, 1 core call, 9 SQL statements (3.1.1: 8; the two revision keys and the line-edit list are three more keys per chat in the same batched read); no connection, query, config read or RPC call per chat or per monitor is added in `push_status_apps`; the line-gap and floor checks are memory only. `_deliver_status_app` reads its revisions and the line-edit list in one `get_configs`; `_update_status_line` in one.

Compatibility: no column or table is added. The three new config keys (`webxdc_urgent`, `webxdc_urgent_seen`, `webxdc_line_edits`) are absent on a 3.1.1 database (read as "no urgent change", "no line edit yet"), and 3.1.1 never reads them, so a rollback works (it recreates its own triggers at start and goes back to its flip bump). The `journal_*` triggers are rewritten at start. Wire protocol between peers, the status app and its delta format: unchanged.

## 3.1.1

### Changed
- **Status apps: a chat with 30 or more monitors waits five minutes between non-urgent updates**, like a chat with 10 or more members (`LARGE_STATUS_CHAT_MIN_MONITORS`; fewer members and fewer monitors keep 60 s). A chat of 90 or 68 monitors with 7 voting nodes each had some monitor or node vote change about once a minute and sent 27-30 app mails an hour, so it sat at the 30 an hour cap and logged "Status app update capped" every hour. The monitor count is the length of the row list the 30 s audit already reads in its one query (and of the state `_deliver_status_app` has built); no query, RPC call or config read is added. The cap is unchanged (30; 12 for chats with 10 or more members and no live session): with a 300 s interval at most 12 non-urgent updates an hour are sent anyway. Urgent changes (monitor edits, incidents: a changed dirty revision) still bypass the interval, and realtime mode (1800 s) is unchanged.
- **The votes of a monitor are hashed in name order.** They arrive in the order the peers answered, so the same state in another order was a new state and an update. `status_state_hash`, `_monitor_sig` (delta) and the audit's skip signature sort them; the state sent to the app and the realtime state keep the order they were built in. Wire protocol: unchanged (same payload, same app, same delta format).
- After the upgrade the stored hash of a chat was taken in arrival order, so a chat whose votes are not already in name order sends **one** update once its interval has passed, which stores the new hash; nothing more is sent while the state is unchanged (`UpgradeFromTheOldHash`). The first delta after that may list more monitors than usual (their old signatures were in arrival order).

Load, simulated chat (90 monitors, 7 nodes, 3 members, a vote flip, a vote reorder or a partial flip every minute in turn, one hour of 30 s passes with the real audit): **30 sends an hour before (the cap) and 12 after**. Per 30 s pass: 7.1 connections before, 3.0 after (a chat held by the interval is no longer built into a state), core calls 1.08 before and after. `python -m tools.loadbench.release310`: 2 connections and 1 RPC call per pass with 200 chats, identical before and after. The sort is per monitor in memory, over at most 7 votes, where the state is already built.

## 3.1.0

Fixes of the security and load audit of 2026-11-30 (findings 1-11 and 13-15; 12 and 16 are not part of this release).

### Security
- **Batch cross-check requests no longer resolve DNS on the database pool.** `_parse_batch_targets` checks the format and literal addresses only; the name is resolved, validated and pinned by `run_single_check` (asynchronous, under the 30 s check deadline), and a name that resolves to a private address still never gets a connection and is answered as a skip. Before, one peer sending batches of slow-DNS names could hold all 10 database workers (about 5 s per target) and starve every check, alert and the scheduler's own database calls.
- **Admin commands need an encrypted message and a stored key.** `_is_dc_admin` refuses a message without a padlock, also when a fingerprint is stored (a forged mail from the admin's address carries no key, but the core still has the contact's key). When only the admin's address is stored (`set_admin.py --email`, `ADMIN_DC_EMAIL`, a `/initadmin` before the key was known), the key of the **first encrypted message from that address** is bound as the admin's key and the admin is told in the reply and in the stored admin chat, and the bind is logged at ERROR with the address; from then on only that key counts. Setups that already have a fingerprint (de2) are not locked out. Unencrypted admin commands (an unencrypted group) are refused now.
- **Limits against amplification** for every sender but the admin: at most `MAX_MONITORS_PER_HOST` (10) monitors of one host per chat and `MAX_MONITORS_PER_SENDER` (500) monitors per sender over all chats (new column `resources.added_by`, the sender's address). Existing monitors are never removed or paused. Targets mirrored from peers are checked at most `PROBE_ONLY_PER_HOST_PER_MINUTE` (6) times a minute per host, and at most `MAX_PROBE_TARGETS_TOTAL` (2,000) of them are active over all peers (the per-peer cap of 200 stays).
- **`BOT_SYNC_DATA`** has the per-sender command budget (30 a minute, like a command), the per-host and per-sender limits, and refuses private and local targets (`is_safe_target_url`, format only). HELLO, HELLO_ACK, CHECK_REQ and CHECK_RESP payloads above 16 KB are dropped before `json.loads`; CHECK_BATCH_REQ and CHECK_BATCH_RESP above 512 KB are dropped, and their sender is verified before the JSON is parsed (they were parsed up to 8 MB first). An unencrypted HELLO or HELLO_ACK matched to a peer by address alone no longer moves that peer's chat.
- **Status page and status app show `redact_url(url)`** (credentials and secret query values are removed); a status link is made to be shared.
- **Mirrored probe targets cannot be taken over:** a second peer sending a URL that another peer still sends (seen in the last day) no longer changes how it is checked. Every peer that asks for a URL is recorded (new table `probe_target_requesters`, filled from `probe_targets` when a 3.0.9 database is opened) and gets this node's results for it; the 200-per-peer cap is counted per requester, and a URL some peer already asked for costs no slot of the 2,000 total. Telemetry reads the requesters in one query per pass. The first peer to send a URL keeps its `type` and `expected_keyword` for as long as it asks for the URL itself (its own request seen in the last day, whatever other peers send); once it has been silent for a day the next peer that sends the URL takes the settings over. A peer that sends a URL first can therefore pick how it is checked while it keeps asking; it cannot redirect the results of the others.

### Fixed
- **Outbox in the watchdog.** A fourth heartbeat, "outbox", beats before every job and every 30 s while the queue is empty, so it ages only while a send never returns (`rpc.send_msg` has no timeout). Before, one stuck send stopped all alerts and replies silently while the scheduler, audit and probe kept the process "alive".
- **Telemetry:** a message with up to 200 metrics did one blocking DNS lookup per metric (10 s deadline, failures not cached, overload dropped the metrics as "unsafe"). Metrics are now checked for format and literal addresses only; the probe resolves and validates at connect time.
- `_admin_contact_id` caches "not found" for 5 minutes (a changed admin or key is looked up at once). Before, an admin key contact the core did not know made every 30 s telemetry tick read all contacts (2 RPC calls each).

### Changed
- **Status apps (`push_status_apps`, every 30 s):** one query for all chats' rows and settings, one `get_existing_msg_ids` for all apps, name and member count from a 10-minute cache, and a chat whose inputs (dirty revision, monitor states, node votes, sent hash and time) are unchanged since its last full evaluation, which found nothing to send, is skipped without a query or an RPC call, and is evaluated again every 30 to 40 minutes (`STATUS_REFRESH_SECONDS` plus a per-chat offset of up to 10 minutes, so the chats of one pass do not come due together), whenever it was last sent, and at the moment its 30-minute full-state refresh becomes due. Name and member count are read from the core every 10 to 20 minutes per chat (10 minutes plus a hashed offset), and when only that cache has expired and the name is unchanged no state is built. Without that spread the first version of 3.1.0 built a full state for every chat in one pass about every 10 minutes (peaks of 537 connections and 215 RPC calls with 200 chats). A chat rename shows up within 10 to 20 minutes (it was noticed on the next 30 s pass).
- `trim_user_chats` runs hourly (was every 10 minutes; about 2 RPC calls per chat per pass over every chat the bot ever had). The peer-chat, hidden-update and app-retire trims keep their 10 minutes.
- Cached for 10 s (and reset at once when the alert mode, share scope, admin chat or a peer changes): peer list, chat alert mode and share scope in `_quorum_resource_ids` (they were read per failing target on every check). The stale-downtime evaluation runs once an hour per monitor (it ran after every failed check; its thresholds are days). The status page reads the peer measurements of all monitors in one query (one per monitor before). A batch answer reads the `/probeignore` list once (once per target before).
- Writes that ran on the event loop go to the database pool or a background writer: the peer activity stamp of a cross-check request, the held-report state and the ping baselines. The ping dictionaries are written on the loop only (the baseline is read on a thread and cached on the loop, the dirty queue is taken in one step before it is stored), so a value written during a store is kept.
- **Ping baselines** are written in one transaction every 10 s (one transaction per ping check that moved the average by 0.5 ms before), rows not updated for 30 days are deleted in the daily cleanup (a steady baseline is re-stamped daily), and `_ping_baseline_cache`, `_ping_bad_streaks`, `_path_traces` and `_path_trace_tasks` are bounded (5,000 / 5,000 / 2,000 / 200).

### Wire
- No change to the peer protocol or the app: every message and field is as in 3.0.9, so 3.0.9 and 3.1.0 nodes work together in any order. A 3.0.9 peer asking for a URL that a 3.1.0 node already probes for another peer now gets this node's results for it too (3.0.9 gave them only to the last writer); the 3.1.0 node needs nothing from the peer for that, and a 3.0.9 node receiving them is unchanged. What changes is behaviour on the receiving side: 3.1.0 answers a batch target whose name resolves to a private address with a skip (3.0.9 refused it at parse and answered "Target refused", also a skip), and ignores a second peer's version of a target another peer still sends. A 3.0.9 peer that sends a CHECK_REQ/HELLO above 16 KB (none does; real ones are a few hundred bytes) would be ignored by 3.1.0.

### Known limits
- The notice of a first-use admin key bind reaches the real admin only when `admin_chat_id` already points to the admin's chat; the ERROR log line is the reliable signal. This is inherent to binding the key on first use; set the fingerprint with `set_admin.py --fingerprint` to avoid it.
- The per-sender and per-host monitor caps can be got around with many sender addresses or a wildcard domain (the host is the name, not the IP). They raise the cost of amplification; they are not a hard bound. Names that resolve to private addresses are kept as mirrored targets; their lookup is cached by the DNS cache and bounded by the per-host rate.

### Configuration
- New: `MAX_MONITORS_PER_HOST`, `MAX_MONITORS_PER_SENDER`, `MAX_PROBE_TARGETS_TOTAL`, `PROBE_ONLY_PER_HOST_PER_MINUTE` (defaults above; passed by `docker-compose.yml`). Documented in the README.

### Load
Generated dataset (`python -m tools.loadbench.release310`, run on 3.0.9 and on 3.1.0, same Mac, 200 status-app chats of 3 monitors, 150 failing targets, 100-target batches, 200 metrics, 300-monitor page, 1,000 pinged addresses, 500 chats; DNS stubbed at 5 ms a lookup):

| Path | 3.0.9 | 3.1.0 |
|---|---|---|
| Status apps, 200 chats, steady 30 s pass, last sent 10 min ago: database connections / RPC calls / CPU | 2,001 / 600 / 162 ms | 2 / 1 / 9 ms |
| Status apps, 200 chats, steady 30 s pass, last sent 66 min ago (nothing changed, nothing sent): connections / RPC calls / CPU | 2,001 / 600 / 171 ms | 2 / 1 / 9 ms |
| Same chats over 61 minutes of 30 s passes, first pass after a start: connections / RPC calls | 2,001 / 600 | 802 / 401 (every chat is evaluated once and its name read) |
| Same, later passes: connections median / average / peak | 2,001 / 2,100 / 2,201 | 2 / 10.3 / 67 |
| Same, later passes: RPC calls average / peak | 600 / 600 | 13.2 / 65 |
| Peer batch of 100 targets: DNS lookups on the database pool / time on one worker | 100 / 724 ms | 0 / 1 ms |
| Telemetry message of 200 metrics: DNS lookups / handling time | 200 / 1,416 ms | 0 / 5 ms |
| 150 failing targets, one check each: database connections / CPU | 450 / 179 ms | 7 / 58 ms |
| Status page of 300 monitors: database connections | 301 | 2 |
| First ping sample of 1,000 addresses: write transactions / CPU | 1,000 / 31 ms | 1 / 10 ms |
| User chat trim, 500 chats: core RPC calls per hour | 6,000 | 1,000 |
| Admin key contact unknown (100 contacts): core RPC calls per hour | 12,240 | 1,224 |

Production size (about 150 targets, 8 peers, 7 status-app chats, journal 1-2k rows a day) is far below these; the status-app pass costs the same 2 queries and 1 RPC call for 7 or 200 chats. `tests/test_release_310.py` has a scale test for each path that fails on 3.0.9. New work per timer: the outbox thread wakes every 30 s when idle (one dictionary write); the ping baseline flush runs with the 10 s transport flush and does nothing when nothing changed; the new status-app signature parses the vote JSON of all status-app monitors once per 30 s (at most 3,000 rows in total). A py-spy profile of de2 and ru against the saved baseline, and the CPU checks 1 h and 24 h after deploy, follow the release.

## 3.0.9

### Fixed
- **Hang of 2026-11-29 (de2).** After a hypervisor stall of the host (kernel soft lockup, about 01:46-01:52 UTC) the Delta Chat core stopped answering. The status page kept answering, but the scheduler loop (checks, summary, audits) and the Delta Chat event handling stopped for 10 hours with nothing in the log, and Docker did not restart a process that had not exited. `deltachat2` waits for an answer without a timeout, and the 30-second audit made such calls inside the scheduler loop.

### Added
- Watchdog (`watchdog.py`). Three heartbeats: the scheduler loop (every pass, at most 5 s apart), the 30-second audit (every finished pass) and a small thread that asks the core a cheap question (`get_all_account_ids`) once a minute. When one is silent for `UPTIME_WATCHDOG_SECONDS` (default 900, `0` turns it off), the bot writes the stacks of all threads to the log and exits with code 70, and `restart: unless-stopped` starts it again. It starts at the beginning of `on_init`, so a core that hangs during startup is caught too (a core start that takes longer than the limit, e.g. a very long database migration, would be restarted in a loop: raise the limit). `docker kill -s USR1 <container>` dumps the stacks on demand, also with the watchdog off.
- The 30-second audit (partial-outage notices, status app push, realtime tick, incident sync) runs as its own task with a deadline (`UPTIME_AUDIT_TIMEOUT_SECONDS`, default 120, `0` = no deadline; a bad value falls back to 120) instead of being awaited inside the scheduler loop. A pass that times out is abandoned and logged; the worker thread of the stuck call stays blocked, so the next attempts wait 60, 120, ... up to 600 s, and a pass never starts while the previous one runs. A stuck call pins one worker of `rpc_executor` (10 workers) per attempt; when all are stuck only the pool queue grows, a few bytes per interval, not threads. While passes keep timing out the "audit" heartbeat ages and the watchdog ends the process with a stack dump that shows the hanging call.
- `docker-compose.yml` passes `UPTIME_WATCHDOG_SECONDS` and `UPTIME_AUDIT_TIMEOUT_SECONDS` to the container (defaults 900 and 120), so `.env` can change or disable them without editing the compose file. Documented in the README.

### Changed
- Incident open/close sync (database only) runs first in the audit pass, so a stuck RPC call in the status app push no longer holds it back.
- The "previous audit still running" warning now shows how long the pass has been running.

### Load
- Per scheduler pass: one lock and one dictionary write. Watchdog thread: one check every 15 s over three heartbeats. Probe: one `get_all_account_ids` per minute (1,440 a day), on its own thread, not through `rpc_executor`. The audit does the same work every 30 s as before; no new database connection, config read, RPC or network call per item.
- Simulation with the real `deltachat2` transport against a core that reads and never answers (real `_AuditRunner`, `rpc_executor`, watchdog and probe, time sped up 1000x): over 6 hours of bot time the thread count stayed between 4 and 13 (maximum 13), and over 48 hours the maximum was still 13; CPU 0.16 s for the 6 hours. The 10 workers of `rpc_executor` are the ceiling; with a dead core the process exits after 900-915 s anyway.
- Pause margin: on de2 (log of 2026-11-28 00:00 to 2026-11-29 01:45, 1,549 summary lines) 1,542 intervals were 60 s and the longest was 69 s. The 900 s limit is 13 times that.
- Log: a dump of about 50 threads is 50-100 KB; even a restart every 15 minutes is about 8 MB a day against the Docker limit of 3 x 10 MB.
- After deploy CPU on de2 and ru is checked 1 hour and 24 hours later against the baseline.

## 3.0.8

### Security
- **Pillow 13**: Raised the pin from `pillow>=10.4.0,<11.0.0` to `pillow>=13.0.0,<14.0.0`; 10.4.0 has many published vulnerabilities (pip-audit). Requires Python 3.11 or newer (the image is `python:3.11-slim`).

### Changed
- `docker-compose.yml`: the CPU cap is read from `UPTIME_CPUS` (default `1`, as before). On a host with 2 or more cores, `UPTIME_CPUS=2` is recommended. Measured on de2 (5 cores, 3.0.3): at a cap of 1 core the container was throttled 1,464 periods (76 s) in 62 minutes and 20-27 votes per 30 minutes failed; after raising the cap to 2, 51 throttled periods (1.5 s) in 5 hours 13 minutes and 7 failed votes per 30 minutes. A default of 2 was not used because Docker refuses a cap above the host's core count and the host `ru` has one core.

## 3.0.7

### Fixed
- Delta updates (3.0.5) were never used in the busiest chats. A chat with 84 monitors and 7 nodes each has a full snapshot above the 60 KB wire limit, so the bot drops node details (latency, error) from every snapshot and sets `details_omitted`; the rule "send a snapshot when details are omitted" then made every update a full snapshot. Measured on a member device one day after 3.0.5: a new instance of the busiest chat had 258 of 260 updates as snapshots of about 51 KB (13 MB a day), only 2 deltas. The rule is removed. A delta carries the `details_omitted` flag like the other `*_omitted` flags, and the significant fields of the changed monitors are the same with or without details, so the app state stays identical (the new test compares each applied delta with a fresh state).
- Test `tests/test_release_307.py` forces `details_omitted` with a tight limit: before the fix every update is a snapshot, after it 19 of 20 are deltas of about 0.9 KB against a 49 KB snapshot, and the 20th is a snapshot again.

### Load
- Nothing new runs on a timer; per update the same two config reads as in 3.0.5, and the delta is smaller than the snapshot it replaces. Takes effect at the next rotation of each affected chat's app instance (instances already posted at version 6 receive deltas immediately).

## 3.0.6

### Fixed
- `/appretire` (3.0.4) could not delete anything for members. The local trim of user chats (`trim_user_chats`, messages older than 24 hours) removed a replaced status app instance from the bot's own database as soon as it stopped being the current one, long before the 24-hour grace of the retire pass was over; the pass then found the message gone and dropped it, and `delete_messages_for_all` needs the message to exist. Found on 2026-11-24: in a chat with 14 old instances on the owner's device, `/appretire sweep` found 0 because the bot's database held only the current one. Now, in mode `on`, the ids on the retire lists are kept out of the local trim until the pass has deleted them. In modes `dry` and `off` nothing changes (the local trim still removes them, so the bot's database does not grow).
- Instances replaced before this release (and before mode `on`) are already gone from the bot's database; the bot cannot delete them on members' devices. `/appretire sweep` only finds instances that are still in the bot's database.
- Cost: one extra query for the retire lists per trim pass (every 10 minutes), only in mode `on`.

## 3.0.5

### Changed
- Status app updates are now small deltas, with a full snapshot now and then. Every update the bot stored on every member's device was a full snapshot of 34-81 KB (84 monitors, 7 voting nodes each), up to 500 a day in a busy chat (about 25 MB a day per member). A new app instance (app format version 6, posted at the normal rotation; no instance is re-posted at deploy, instances at version 5 keep receiving full snapshots exactly as before) receives, as stored update, either a snapshot (the current payload plus `"snap":1`) or a delta `{"v":6,"delta":1,"base":<generated_at of the previous update sent to this instance>,"generated_at":...,"chg":[full monitors that are new or changed],"rm":[ids no longer present], chat, counts, events, event_serial, incidents, partial_outages, *_omitted}`. A monitor counts as changed when a field `status_state_hash` treats as significant changed (id, name, url, type, status, since, each node's name and status); latency, error and 30-day uptime drift travel with snapshots only, as the 30-minute refresh does today. A snapshot is sent for the first update of an instance, for the 30-minute refresh, for every 20th update, when the delta would be larger than 60 % of the snapshot (or over the size limit), when the previous-state record is missing or unreadable, when the clock did not advance, and for instances below version 6. After each successful send the bot stores `webxdc_sent:<chat id>` = `{"g": generated_at, "m": {monitor id: 8 hex characters of its significant fields}}` (about 4 KB for 84 monitors); a failed send does not change it.
- The app applies a delta only when `delta.generated_at > held.generated_at && delta.base <= held.generated_at`: it must hold a state at least as new as the base. If the base is newer than what it holds it missed an update, ignores the delta and waits for the next snapshot (at most 20 updates, or 30 minutes of drift). Applying replaces the listed monitors by id, removes `rm`, keeps the order (down, partial, up, paused, then id) and replaces the small top-level fields. The realtime frames still carry full snapshots and the realtime path is unchanged; its handler now goes through the same accept function.
- `/appdelta [on|off]` (admin; config key `status_app_delta`, default `on`) is the rollback switch: `off` sends snapshots only, as before. `/help` and `/stats` show it.
- `tools/loadbench/release305.py`: benchmark of the update size and CPU.

### Load
- What runs: nothing new on a timer. Per status update actually sent (already limited by the existing interval and hourly cap): one pass over the chat's monitors (84 in the fixture) to hash their significant fields and compare them with the stored record, in memory; one batched config read (`webxdc_sent:<chat>` and `status_app_delta`, in one query) and one extra config write (`webxdc_sent:<chat>`). No database connection, config read, RPC or network call per monitor. Snapshot-only paths (first, refresh, every 20th, version 5) read nothing extra.
- Measured (`python -m tools.loadbench.release305`, 84 monitors x 7 nodes, 100 updates of 1-3 flipped monitors, stub RPC, development Mac): old, snapshots only, 49.4 KB per update, 4,953,236 bytes per 100 updates, 6.2 ms CPU per update (whole delivery pass); new, deltas, first update 49.4 KB, median 3,135 bytes, 545,363 bytes per 100 updates (9.1 times less), 6.2 ms CPU per update. A one-monitor change is a 2.6 KB delta.
- The tests (`tests/test_release_305.py`) assert the size bounds, the snapshot rules, the merge round trip (also in Node when installed, against the app's own code), and at most one extra config read and one extra write for 150 monitors; a delta does no database or config access.

## 3.0.4

### Added
- Deletion of old status app instances on the members' devices. Every status app the bot replaces (after 7 days or more than 500 updates) stays in every chat member's database for ever; a full instance holds up to 501 status updates of 34-53 KB, about 26 MB. Measured on the owner's client: two busy chats held 36 instances, 503 MB, after 12 days. The 3.0.3 trim only deletes the bot's own hidden carriers in its own core database. Now, when a new instance is posted, the replaced id is recorded (config key `webxdc_retire:<chat id>`, a JSON list of `[message id, replaced at, failed attempts]`), and a pass of the existing 10-minute trim timer deletes every recorded id with the core RPC `delete_messages_for_all` once it was replaced at least 24 hours ago. An id is never deleted when it is the chat's current instance, a status line, an open incident or a peer channel app, or when the chat's current instance no longer exists (then the whole chat is left alone). An id that no longer exists is dropped. A failed call is logged (WARNING), the ids stay and are tried again next pass; after 5 failed attempts an id is dropped.
- `/appretire [off|dry|on|sweep]` shows or sets the mode (config key `app_retire`, default `dry`). `delete_messages_for_all` is irreversible and visible to every member, so only `on` deletes or records anything for deletion: `dry` makes the automatic pass log how many it would delete (INFO) and keeps the list (rotation still records); `off` records nothing, deletes nothing and the pass makes no RPC call. `sweep` (admin, run in the chat) finds the old instances that exist from before this release: the bot's own webxdc messages (sent by the bot itself, not the current instance, not the status line, not a peer channel carrier) whose app is named `Uptime Status` (the name in `webxdc/manifest.toml`; the peer app is `Uptime peer link`), older than 24 hours. In `dry` it only reports how many; in `on` it records them. The number of updates in an instance is not known to the bot without reading all of them, so the reply gives the instance count (each holds up to 501). `/stats` and `/help` show the mode.

### Load
- What runs: one pass per 10 minutes on a worker thread, inside the existing trim timer (no new timer). Per pass: one query for all retire lists, one for the current instances, one for the protected ids, at most 100 ids in total (not 100 per chat), one `get_existing_msg_ids` call for the whole pass, at most 2 `delete_messages_for_all` calls of at most 50 ids (2 ms pause between them), and one config write transaction for all changed lists. No RPC, database or config read per id or per chat inside the loops. Rotation adds one config write per rotation (once per chat per 7 days at most). `/appretire sweep` is a manual admin command and reads each of the chat's webxdc messages once (at most 1,000).
- The scale test (`tests/test_release_304.py`, 300 chats, 5,000 recorded ids) asserts the bounds above and fails on code without the pass.

## 3.0.3

### Added
- Cleanup of hidden status update messages. The core keeps every status app update the bot sends as a hidden message of its own (10-80 KB, the whole update in the `param` column, 900-1,700 a day) and never deletes it; the chat trims only see visible messages. On de2 this was 12,920 messages and 457 MB of a 628 MB core database. Every 10 minutes (the existing trim timer) the bot reads the ids of the oldest such messages from the core database and deletes them through the core RPC in chunks of 50, with the realtime lock held for one chunk at a time, like the peer chat trim. A message is only a candidate when it is hidden, of type 10, sent by the bot (`from_id` 1), older than 24 hours, has a `param` over 1,000 bytes and contains the update marker `E={`. The current status app and status line messages, open incident messages, the peer channel app messages and every visible message are never deleted.
- `/hiddentrim [off|dry|on]` shows or sets the mode (config key `hidden_trim`). The default is `dry`: each pass logs how many messages it would delete and their size (INFO) and deletes nothing. `on` deletes, `off` does nothing and does not open the core database. `/stats` shows the mode, the number deleted since start and what the last pass found.
- `tools/loadbench/release303.py`: benchmark of one pass on a fake core database.

### Load
- What runs: one pass per 10 minutes, on a worker thread (never on the event loop). It opens the core database file once, read-only (`mode=ro`, `query_only`), runs one query that reads at most 500 ids (`ORDER BY id LIMIT 500`, so the oldest first and the scan stops after 500 hits), and closes it. No connection, config read or RPC per row. In mode `on` it issues at most 10 `delete_messages` calls of at most 50 ids (about 4 ms per message measured on de2, so about 2 s a pass in chunks, the realtime lock held for about 200 ms at a time). At 900-1,700 new carriers a day (6-12 per pass) a backlog of 500 per pass (72,000 a day) clears in under a day. If the core database file is not found or cannot be read, one warning is logged and the pass is skipped.
- Measured (`python -m tools.loadbench.release303`, fake core database of 140,000 rows, 12,920 hidden carriers of 10-80 KB, 445 MB, on a development Mac): read only pass 13 ms CPU (1 connection); worst case without any candidate, a scan of the whole table, 12 ms CPU; pass in mode `on` 500 deleted, 10 delete calls, 1 connection, about 2.3 s wall with a stub RPC that takes 4 ms per message. The tests (`tests/test_release_303.py`, 20,000 rows) assert at most one core database open and at most 10 delete calls of 50 ids per pass.

## 3.0.2

### Fixed
- Answer cross-check requests that the probe admission turns away instead of dropping them in silence. One batch now reserves at most 5 worker slots (was 10) so a second request of the same peer fits next to it, and a request that does not fit the per-requester cap of 10 gets the free slots instead of nothing. A multi-target batch (3 targets or more) is never granted fewer than 3 slots, so a batch is not left running on one or two workers past its requester's deadline; it is rejected instead. A request that is still rejected gets an immediate `skip` answer (error text `Busy: ...`; at most 20 per minute per peer and 30 per minute in total; never over the 120 requests per minute or the 10,000 id bound; rejected requests count towards the 120 per minute), which every version files as an abstention, so the requester no longer waits its 25 s. A node that receives such a busy answer does not treat it as a real answer: it does not store it as a measurement (an earlier up or down stays), does not record a successful round trip, and counts it like a failed answer for the vote backoff of that peer. Production saw 34 of 36 drops on ru turn into a `got no answer` on de2 25 s later: a grid batch of 11 targets held all 10 slots and the next urgent batch was dropped. Admission for one requester is unchanged in total (10 slots, 20 global, 120 requests per minute). With a grid batch of 11 targets: slots held 10 -> 5, an urgent request after it 0 answers -> 1 answer. `/stats` shows requests turned away (last hour, since start) and how many got fewer workers.
- Always acknowledge an authenticated realtime request frame, also when its request is rejected. A rejection used to count as an ACK failure on the sender, and two in a row marked the link DOWN and sent every pending frame by mail (120 mail fallbacks in 24 h on de2).
- Read the bot's own key fingerprint once per account and process instead of on every incoming peer message. Each `get_chat_securejoin_qr_code` call made the core store a new invite token (460,625 rows, 24-30k a day on de2, never deleted) and cost an extra core write and RPC on the event thread. For 1,000 incoming peer messages the calls fall from 1,000 to 1. A failed lookup is not cached. The same helper (`dc_fingerprint.py`) is shared by the sibling bots.
- Delete trimmed peer-chat messages in chunks of 50 (was 500) and hold the realtime lock for one chunk at a time (the check of which message ids are protected and the delete RPC of that chunk), releasing it between chunks (with a 2 ms pause, so a waiting thread can take it). The event thread and the event loop wait for at most one chunk (about 200 ms) instead of the 1.6-6.8 s a pass of about 430 messages kept the lock, and a just-accepted carrier OFFER is still protected against deletion in every chunk. For 430 messages, the longest wait of a second thread for the lock fell from 1,622 ms to 191 ms, the time of one chunk (`python -m tools.loadbench.release302`, 3.8 ms per delete as on de2); the pass takes the same time.
- Wait up to five seconds for readers that are still opening the old database file when the file is replaced, instead of failing. This only affects tests that recreate the database; production never replaces the file.

### Added
- `tools/loadbench/release302.py`: before and after micro-benchmark for these changes.

## 3.0.1

### Fixed
- Close nested SQLite readers safely during database replacement and shutdown.
- Store in-flight check results under the current local node name after a rename.
- Normalize legacy local measurement sources during database initialization.
- Count remote measurements in SQLite for `/peers` and load only remote rows for status page badges.
- Read an uncached local node name without waiting for ongoing database writes.
- Reuse one read-only SQLite connection per thread, release read snapshots when a checkout is closed or collected, and let active reads finish during shutdown or database replacement. At 10,000 monitors, pooling alone reduced the status app workload from 19,996 reader opens and 11.32 s of CPU to 602 SQLite opens and 1.57 s.
- Batch incident and partial-notice reads, use the partial index for unlinked open downtime, and skip expired resolved incidents before joining their downtime history. With pooled readers, report notices fell from 8.28 s to 2.98 s of CPU and startup from 5.66 s to 2.83 s.
- Reuse monitor data and batch settings and incident history during status app updates. At 10,000 monitors, CPU fell from 1.63 s to 0.78 s and measured rows from 126,783 to 99,303 across two passes.
- Use the partial outage end-time index for open journal entries. Skip outage events already recorded and ended partial outages without a journaled start. At 10,000 monitors, report notices used 3,421 write transactions per simulated minute, down from 45,304.
- Skip startup cleanup after a recent run, prune old records in batches, and retry failed runs after ten minutes. A saved cleanup time in the future makes cleanup due immediately. On the 90-day fixture, cleanup finished in 8.29 s with a 31 ms longest write lock hold. The previous run exceeded 60 s.
- Keep local measurements when saving probe-only results, including during a local rename. At 10,000 monitors and 4,000 mirrored targets, local measurements retained rose from 1,000 to 14,000 while the 1,000-row quota per remote peer stayed in place.
- Sweep expired DNS entries at capacity and evict the least recently used live entries as needed. Keep the 20,000 most recently written vote keys. The second pass hit all 12,000 DNS hosts and 10,000 vote keys, up from zero hits in both caches.
- Start the realtime ACK timeout after the RPC send succeeds and discard tracking for cancelled or expired sends. With a simulated 3.5 s queue delay, all 10 peer links stayed up and mail fallbacks dropped from 20 to zero.
- Limit recovery checks for down realtime peer links to every five seconds while no fresh activity arrives. Seven offline peers used 84 connections and dispatches per minute, down from 840 connections and 420 dispatches, with CPU time down from 328 ms to 45 ms per simulated minute.
- Cache the local node name between checks and invalidate it on rename. In 1,000 lookups, connections dropped from 1,000 to 1 and CPU time from 342 ms to 0.94 ms.
- Stop opening a database connection per outage row in the 30 s journal pass. It read a setting for every partial outage and incident of the last 30 days through its own connection, which made it the biggest CPU consumer of the bot. Settings are now read in one query per pass.

## 3.0.0

### Added
- Add the optional iroh peer channel (off by default; `/peerrt off|canary|on`). Nodes that enable it exchange votes and telemetry directly, with mail as an automatic fallback. Mixed meshes with older nodes keep working over mail.
- Privacy note: enabling the channel lets the two paired bots see each other's network address (IP), because iroh connects peers directly or through relays. Leave it off if this is not acceptable.
- Join accepted peer channels, exchange authenticated heartbeats, and show channel health and round-trip time in `/peers` and `/stats`.
- Send cross-check requests and answers over healthy iroh peer channels. Fall back to mail after three seconds without acknowledgment or when the channel goes down. Count one answer per peer and show round-trip times by transport in `/stats`.
- Send peer telemetry over healthy iroh channels, with full snapshots at the peer interval, a ten-second window for status changes, and an hourly mail keepalive. Resume regular mail on the next tick after a channel goes down. Valid realtime frames keep peers online, and `/stats` counts realtime METRICS.

### Fixed
- Send a realtime ping every 30 seconds on each side so both peers can measure their own round-trip time while replying to each other.
- Announce peer capability changes on the next telemetry tick, including when the realtime preview is enabled on idle peers. Limit changes to three attempts per peer in ten minutes and send the carrier offer after announcing `rt1`.
- Recover deleted peer channel apps on the next telemetry tick, including after restart, and check once a minute for missed deletions, offer retries, and rotation. Replace an accepted app promptly after a reset or after re-enabling the preview.
- Acknowledge realtime check requests only after admission so requests rejected at capacity can fall back to mail.
- Coalesce and rate-limit cached check answers while honoring the first mail fallback.
- Validate telemetry message IDs and deduplicate them per verified peer.
- Satisfy capability requests over realtime so healthy channels can rotate after 14 days.
- Send hourly mail heartbeats when an established peer channel is down and there are no targets to share.
- Validate incoming telemetry in bounded worker queues so DNS cannot stall peer event delivery.

## 2.44.2

### Fixed
- Fix the METRICS mail volume regression in 2.44.0. Status changes now wait for the peer’s normal interval of at least two minutes, and idle snapshots still go out every five minutes or longer if the peer requests it. `/stats` shows how many METRICS messages were sent on change and while idle.

## 2.44.1

### Fixed
- Disable core dumps for the bot and its Delta Chat RPC server on supported systems.

### Added
- Notify the admin about existing core dumps, show them in `/stats`, and let the admin remove them with `/rmcore`.

## 2.44.0

### Added
- Show outgoing mail by kind for the last 24 hours in `/stats`.

### Changed
- Send unchanged peer telemetry every five minutes and prompt updates on monitor or probe status changes, at most once per peer every 20 seconds. Continue to honor longer intervals requested by peers.

## 2.43.2

### Fixed
- A target that answers `429 Too Many Requests` is no longer counted as down. A site that limits request rates answers some nodes and refuses others, which made monitors flip between down and recovered every few minutes. The node now abstains for that check (like a node that cannot check the target): no vote, no alert, no status change. Real errors (5xx, timeouts, refused connections) are unaffected.

## 2.43.1

### Changed
- Send fewer peer vote mails by batching routine revotes on shared time ticks and spacing out votes for ongoing outages.
- Pause routine votes to peers after repeated timeouts, probe them after the pause, and show active pauses in `/stats` and `/peers`.

## 2.43.0

### Added
- Show disk usage and the largest files and directories in `/stats`, and warn the admin when disk space is low.

## 2.42.0

### Added
- Track peer mail counts and bytes by message kind, including realtime advertisements, and show 24-hour mail counts, round-trip percentiles, and timeouts in `/stats`.

## 2.41.0

### Added
- Missing-keyword errors show a short, redacted response excerpt or a byte count for binary data.

## 2.40.1

### Fixed
- Apply large-chat mail pacing when live mode is enabled and no live session is active.

### Changed
- Start large-chat mail pacing at 10 members.

## 2.40.0

### Added
- **Live status app.** The status app can update over the webxdc realtime channel (iroh) while it is open: a "Live updates" button in the app, remembered per device, shows "Live · checked HH:MM:SS" and refreshes within seconds. Turn it on per chat with `/report live on|off` (default off, same permission as `/report`, shown in `/report` and `/help`). The bot joins the channel when the app announces itself and leaves 3 minutes after the app goes quiet. In a live chat the routine status mail interval is 30 minutes, and only while the app really talks to the bot; when it stops, the normal mail behavior and the status line return. Privacy: live mode connects the app directly to the bot and to other members who have it on, so they can see each other's IP address; the app says so.
- **Recovery after a restart.** An open app that gets no answer for 3 minutes leaves and joins the channel again, so a bot restart or deploy no longer leaves it on "no news" until reopened.
- **Less mail in large chats.** A chat with 20 or more members without live mode gets routine status updates at most every 5 minutes and at most 12 per hour. Incidents, monitor changes and notification journal entries still go out at once.

### Changed
- App layout version 5: the app is posted again once in every chat that has it enabled.
- A fresh app instance gets its first state without waiting for the old instance's attempts.
- `STATUS_REALTIME_CHATS` (comma-separated chat ids) still turns live mode on for those chats.

### Known limits
- Live mode serves the bot that posted the app; with several bots in a chat each has its own app.
- The app shows latency only in per-node lines, which need votes from peer nodes.

## 2.39.0

### Added
- The diagnosis of a failed check runs inside the check's overall deadline (it gets what is left, and none starts with less than 2 s left), so a failing target never takes longer than before.
- A GET check whose body stops after a few KB says so: `Freeze? Stalled after 10 KB of 2.0 MB` (below 64 KB; above it `Stalled after 100 KB of 5.0 MB`, a slow link, no tag). This is what the TSPU "freeze" of hosting networks looks like: the connection opens, a few packets pass, then nothing and no reset. It needs a `Content-Length` and a body read (GET: after a `405`, for keyword monitors, or when HEAD is not enough); a HEAD check never reads a body and a response without length (a stream) is read once as before.

### Changed
- With a known `Content-Length` the body is now read until the limit (16 KB, 128 KB for a keyword) instead of one read of whatever has arrived, so a keyword in a later part of a larger page is found. A body that stops early now makes the check DOWN instead of UP with an empty body.

## 2.38.0

### Added
- `/ping` shows where redirects lead: `↪️ Redirect: `301` → `https://example.com/`` after the response line, with every hop of a chain (each URL cut to 120 characters, secret query values hidden). It shows what this node's own check saw; peers' lines and the peer protocol are unchanged.

## 2.37.0

### Added
- Failed HTTP(S) checks now say when the failure looks like filtering: a second probe from the same node compares the real name with a neutral one. `SNI block?` (https: the handshake with the name is reset or hangs, a handshake without it is answered), `HTTP Host block?` (the same for the Host header of a plain http request) and `DNS spoofing?` (the system resolver answers other addresses than 1.1.1.1 / 8.8.8.8, and only the public answer works). The tag shows in the node's vote line (`🔴 RU (SNI block? Connection reset by peer) · 🟢 DE (44ms)`). When both probes fail, no tag is given: the address itself is unreachable and the other nodes' votes tell a dead server from a block by IP. The status of a monitor never depends on it; older peers show the text as it is. A diagnosis runs at most once per target in 5 minutes, 8 at a time, within 10 seconds. `BLOCKCHECK=0` turns it off, `BLOCKCHECK_RESOLVERS` sets the public resolvers.

## 2.36.0

### Security
- Enforce transactional monitor quotas for new additions (300 per chat, 3,000 total, configurable), field lengths, a 30-command sliding budget per non-admin sender/chat, and byte limits before parsing sync or peer messages; existing monitors stay unchanged.
- Bound the outbox to 2,000 pending items, dropping routine replies before alerts or peer protocol traffic, with a drop counter and throttled warnings.
- Trust forwarded web addresses only through configured `TRUSTED_PROXIES`, bound and expire client rate buckets, cap dashboard rendering at four concurrent requests, and cache rendered pages per token for 15 seconds while retaining security headers.

### Changed
- Fetch automatic monitor titles in bounded background workers with a five-second overall deadline; add without a title on timeout or saturation.
- Resolve DNS with five-second deadlines and a bounded system-resolver pool, check `/ping` cooldowns before validation, and apply one 30-second probe deadline across DNS, redirects, HEAD/GET fallback, body reads and cleanup.

## 2.35.0

### Fixed
- Keep HTTP keyword requirements separate when scheduling checks and reusing peer results across chats.
- Resolve incidents only when no linked downtime remains open, reloading concurrent failures instead of announcing recovery.
- Retry initial incident and partial-outage notices after definite core rejections, up to three attempts at least five minutes apart; uncertain sends keep their at-most-once claims.
- Pin status lines only after server delivery and at least 60 seconds since posting; pending pins retry on the 30-second audit before the app's first state and old-message unpins.

### Security
- Admit inbound single and batch probes through one 20-slot bound, with at most 10 outstanding probes and 120 requests per minute per peer, a bounded 10-minute replay cache, and throttled warnings.
- Reject node-name collisions during HELLO, HELLO_ACK, enrollment and renaming, preserving existing peer names. Known limitation: votes and measurement replacement still use collision-checked display names rather than immutable peer identities.
- Retain peer measurements by local receive time, clamp claimed timestamps to seven days ago through 60 seconds ahead, keep at most 1,000 measurements per peer identity, and prune mirrored targets unseen for seven days.

## 2.34.2

### Security
- Reject all non-global probe destinations, including shared address space, except the supported Yggdrasil overlay.
- Require an exact administrator fingerprint when configured; missing sender keys fail closed and log at most once per sender per hour.
- Honor environment-configured owners consistently and claim initial ownership atomically.
- Generate peer invitations only in an encrypted private chat with the administrator.
- Prevent status page caching and referrer disclosure, including error responses.
- Bound incoming monitor sync payloads to 64 KB, log only counts and resource IDs, and redact credentials and secret query values in monitor URL logs.
- Hide non-global intermediate hop addresses in degraded-path diagnostics.

## 2.34.1

### Fixed
- Status apps update on significant changes; changing latency, node errors and uptime refresh only alongside another update or after 30 minutes when values changed.
- Fresh app instances receive their first state even when the rolling hourly cap is full; later updates and status line edits still respect the shared cap.
- Capped updates and status line edits log a warning at most once per chat per hour and appear in `/stats`.

## 2.34.0

### Added
- Pinned plain text status lines after each status app, with compact monitor names and in-place edits sharing the app update cap.
- Live monitor name/URL filtering, full URLs, incidents and partial outage history in the app.

### Changed
- App bubble summaries show counts only; updates no longer contain a document title. Outage info and journal entries use short names and node counts.
- Enabled chats receive a new app and pinned status line once on upgrade; the old pinned app is unpinned. Rotation replaces both messages and unpins the previous line.
- Local chat trimming preserves the current status line as well as the app and ongoing incidents.

## 2.33.0

### Added
- Status app summaries name failing monitors in the bubble and pinned bar, with bounded text and paused monitors excluded from failures.
- A 30-day chat event journal for monitor edits and delayed outage starts/recoveries, with the last 20 events shown in new apps. Both app modes send short system info lines for outage events.
- Local user-chat trimming every ten minutes: keep one day, the newest 20 messages, the current app and ongoing incident messages; core device retention is a 30-day safety net.

### Changed
- Rotate apps after seven days or more than 500 updates, preserving the hourly re-post guard and rolling update cap. Old instances remain in the chat.
- Monitor edits bypass the app's 60-second debounce while respecting the core interval and 30/hour cap.
- Existing app instances receive event data but show their original layout until the next rotation. `/report app off` followed by `on` resumes the same instance and does not refresh its layout.

## 2.32.1

### Fixed
- **Status App Never Got Its First Update**: it called `rpc.get_chat`, which the core does not have (`Method not found`, hidden by mocks in the tests), so the app was posted and pinned but stayed on "Waiting for the first update". The chat name now comes from `get_basic_chat_info`, which also fixes the chat name on the web status page. A new test checks every `rpc.<method>` used by the bot against the installed core's schema.

## 2.32.0

### Added
- Opt-in pinned webxdc status app: `/report app on|only|off`, full monitor/node snapshots, light/dark themes, debounced updates and a rolling hourly cap. App-only mode suppresses outage chat notices while keeping detection, incidents and statistics active.

### Changed
- Keep local bot messages for seven days and re-post expired/missing status apps, with an hourly re-post guard. Peer chat trimming remains separate. Pending notices from app-only time are dropped when notices resume.

## 2.31.0

### Changed
- Shorter plain-text incident and partial outage messages, with compact monitor lines and targets shown only when different from the name. All available node votes, flags, errors and latencies remain visible, including after recovery; report delays are unchanged.

## 2.30.0

### Added
- **Per-Chat Report Delays (`/report`)**: Partial outage notices now wait 10 minutes and incident messages wait 2 minutes of continuous DOWN by default. Any chat member can change either delay (0–1440 minutes), disable partial notices with `/report partial off`, or restore immediate reporting with `/report all`. `/status` shows the current settings.

### Changed
- **Short Outages Stay Silent**: Recovery notices follow only an announced outage. Detection, stored outage history and uptime statistics remain immediate; pending delays survive restarts, with uncertain sends dropped to avoid duplicate messages.

## 2.29.0

### Added
- **Centralized Node-Specific Target Ignoring (`/nodeignore`, `/nodeunignore`)**: Administrators can now centrally exclude targets and patterns from being probed on specific remote peer nodes (e.g. `/nodeignore RU* facebook.*`, `/nodeignore *home *:25`, `/nodeignore Node-1 https://site.org/`).
  - Wildcard pattern matching (`*`) is supported for both node names and target patterns.
  - Cross-check requests for matching targets are no longer sent to those nodes over the network, saving relay bandwidth and preventing false DOWN or DEGRADED votes.
  - Incoming peer telemetry reports for matching targets from those nodes are discarded and do not trigger votes.
  - Adding a rule immediately cleans up existing stale peer measurements for matching pairs.
  - `/nodeunignore <node_pattern> [target_pattern]` resumes checks for individual rules or all rules for a node pattern.

## 2.28.0

### Changed
- **Delta Chat Core 2.66.0**: `deltachat-rpc-server` is pinned to 2.66.0 (was 2.65.0). Core 2.66 removes the `configured_addr` config: `get_config("configured_addr")` now fails with "unknown key", and `addr` has been empty since core 2.61. The bot's own address now comes from its self contact (`dc_fingerprint.get_self_addr()`), which the core fills from the primary relay; this also works on older cores.
- **Account List Shows Addresses Again**: The account overview printed `None` since core 2.61, because it read `addr`.

## 2.27.0

### Changed
- **Display Name Shows the Node**: Without `DISPLAY_NAME` (or `display_name` in the Home Assistant options) the bot is named `Uptime Bot (<node name>)` instead of `Delta Chat Uptime Bot`, so peers and the admin can tell the nodes apart. `/nodename <name>` updates it right away, no restart needed; contacts see the new name with the bot's next message. A display name set by the operator is never touched.

## 2.26.6

### Security
- **Admin Check No Longer Fooled by a Display Name**: The contact's key fingerprint was found by searching the whole `get_contact_encryption_info()` text for hex strings, including the line with the contact's display name, so a contact named `x<admin fingerprint>x` passed the admin check. The fingerprint is now read only from the lines under each key header, and the bot's own key is recognised by the fingerprint in its invite link instead of by its address. When the keys cannot be told apart the check fails instead of guessing. The code is in `dc_fingerprint.py`, shared verbatim between the bots.
- **Bot's Own Key Was Never Filtered Out**: It was read from the encryption info of contact 1, which the core refuses for special contacts, so the fingerprint lookup returned both keys and `/initadmin` could store the bot's own key as the admin's, letting every contact with a key pass the admin check. The running nodes were checked: none had stored it.
- **Admin Notices Could Reach Another Contact**: The admin's key contact was found by a substring search of the same text, so the display-name trick also redirected admin notices. It now compares the parsed fingerprint.

### Changed
- **Ready for the Core 2.66 Fingerprint Format**: Core 2.66 prints `Me:` instead of `Me (address):` and sorts the key blocks by fingerprint, so finding a key block by address stops working. The new parser handles both formats.
- **Peers Keep Their Key Binding on Core 2.66**: Peers are identified by their key; the peer's key block was picked by its address, which core 2.66 no longer prints.
- **Shorter Landing Page Blurb**: The federated checks feature text is shorter.
- **Core Pinned to 2.65.0**: `deltachat-rpc-server` was `>=2.62.0`, so any image rebuild pulled core 2.66.0, which removes the `configured_addr` option the bot still reads. Core upgrades are now made on purpose, after reading the core changelog.

## 2.26.5

### Fixed
- **A Peer With Broken DNS No Longer Floods Revotes**: A peer whose DNS failed reported 50-60 targets DOWN that were UP here, and still answered DOWN when asked again, so none of the per-target holds applied: one node caused about 600 revotes in 2.5 hours and a CPU peak on the server. When a peer's report names 10 or more targets that are UP here, all its reports are now ignored for 30 minutes (logged as a warning, counted among the held reports in `/stats`).
- **Admin Notices Reach the Admin After Their Address Changed**: The admin's key contact was looked up by the address given in `/initadmin`. After the admin moved to another transport (an address on another relay) the key contact has a different address, so none was found and notices went to the address-only contact, which fails with `e2e encryption unavailable` (25 failed notices in a few hours). If no key contact matches the address, the key contacts are now searched by the admin's fingerprint.

### Changed
- **Landing Page**: The landing page lists the federated multi-location checks.

## 2.26.4

### Fixed
- **GET Is Memorized When Only HEAD Fails**: A monitor switched to `GET` for good only after `405 Method Not Allowed`. A server that answers `HEAD` with another error but `GET` with 200 - changedetection.io returns `500` to `HEAD /login` and logs a traceback - stayed green through the `GET` fallback, but got the failing `HEAD` again on every check from every node. Now `GET` is memorized when `HEAD` returns any 4xx/5xx and the `GET` right after it succeeds; if `GET` fails too, nothing is memorized. Timeouts and connection errors are handled as before.

## 2.26.3

### Added
- **Peer Versions**: Telemetry now carries the bot version, and the version a peer announces (in telemetry, or in the peering handshake of older versions) is stored. `/peers` shows each peer's version, marked ⚠️ when older than this node; `/stats` lists the outdated peers in one line. Peers that do not send it yet are shown as `≤2.26.2`.

## 2.26.2

### Changed
- **Unconfirmed Peer Reports Are Held Longer Each Time**: A report its own sender does not confirm when asked (it answers UP) was ignored for 10 minutes, so an older peer that keeps reporting a target wrongly (e.g. an `smtp://` target it checks as a web page) started a vote every ~10 minutes per target: still ~300 votes an hour from ~50 such reports. The hold now doubles each time in a row - 10, 20, 40, 80, then 120 minutes - and starts over when the peer confirms a report (it then still makes the target DEGRADED as before) or after two hours without one; an unanswered vote changes nothing. Holds are kept in the database (`held_reports`), so a restart no longer starts all of them over with a burst of votes.
- **Download Limit 64 KB Instead of 1 Byte**: The intent was to skip attachments, but with a limit of 1 byte the core treats every incoming message, plain text too, as too large and fetches it later one by one instead of in the normal batch - peer answers and telemetry took that slow path. With 64 KB the protocol messages arrive normally, while photos, GIFs and files sent to the bot are still not downloaded.

## 2.26.1

### Changed
- **Telemetry Interval Set by the Receiver Too**: In a star (one hub linked to every node, each of them only to the hub) every leaf has one peer and kept sending every 2 minutes while the hub received from all of them - the hub's load grew with the mesh and the leaves could not know. Telemetry now carries `desired_interval` (how often the sender wants to receive, from its own peer count: 2 / 3 / 5 minutes), and each node sends to each peer at the longer of its own interval and that peer's wish. The broadcast runs every minute and sends to the peers that are due; `telemetry_interval` in each message is the interval for that receiver. In a full mesh nothing changes; older peers ignore the field and keep 2 minutes. `/stats` shows to how many peers telemetry goes less often.

## 2.26.0

### Added
- **`/stats`** (admin): version and uptime; CPU of the bot and of the Delta Chat core over the last minutes and since start (from `/proc`); sizes of both databases; monitors by type and state; checks in the last minute; mail received and sent in the last hour; outbox counters and what is waiting; peers online and unstable, the telemetry interval, votes sent and reports held back in the last hour, protocol messages deleted; relays. What took SSH sessions to find on 2026-10-26 is now one command.
- **Telemetry Interval by Mesh Size**: every 2 minutes up to 10 peers, 3 minutes up to 20, 5 minutes beyond, so the relay's send limit (60 a minute) keeps room for alerts and votes. The interval is announced in the telemetry (`telemetry_interval`); receivers mark a peer offline after 3 of its own intervals (older peers: 2 minutes, as before).
- **Votes Ask the Most Stable Peers**: a vote asks up to 7 peers. In meshes of up to 7 peers that is all of them (no change today); beyond that the node whose report started the vote plus the others that are not unstable now, failed targets alone least often in the last day and were heard from most recently. Cost per vote stops growing with the mesh.

### Fixed
- **Trimming Peer Chats Stopped at a Message Already Gone**: the core's `delete_messages` stops at the first message that no longer exists - usually one its own `delete_device_after` removed meanwhile, as both start with the oldest (`Could not trim peer chat 11: Message Msg#37104 does not exist`). Such a chunk is now deleted one message at a time, skipping the missing ones.

## 2.25.4

### Fixed
- **Peering by Invite Link Was One-Sided**: `/addpeer <link> token=...` sent the HELLO with the invite token right after `secure_join()` returned, before the handshake had finished; the core had no key for the other bot yet and only sends encrypted, so the HELLO failed and was lost. This bot then sent cross-checks to the other one, which did not know it and dropped them ("Dropping check request from untrusted sender"). The HELLO is now sent from the background once SecureJoin has finished, retried every 5 s for up to 2 minutes; if it never goes out, the admin gets a notice to run `/invitepeer` on the other bot again. Re-running `/addpeer` with a new token repairs an already one-sided link (the peer is recognised by its key).

## 2.25.3

### Fixed
- **Delta Chat Core at 40-65% CPU**: Peer chats carry only protocol messages, handled as they arrive, but they were kept for the account's `delete_device_after` (a day, which incident edits in user chats need): 65k messages, a 175 MB database, and the core spent ~0.5 s CPU per message (~0.1 s in a bot with a small database). Every 10 minutes (and at start) all but the newest 20 messages of each peer chat are deleted on this device.
- **Reports Their Own Sender No Longer Confirmed Started a Vote Every Few Minutes**: Older peers (smtp targets checked as web pages, degraded after one burst) reported a target in telemetry and answered UP when asked a minute later; the target stayed UP and the next report started the next vote: 273 cross-check batches an hour to each of 5 peers, mostly one target each. When the reporter itself answers UP to the vote its report started, its reports of that target are ignored for 10 minutes (30 minutes for unstable nodes, as before).

### Added
- **`/health` Endpoint**: `{"status": "ok", "version": "2.25.3"}` (also for `HEAD`), without database or page, for monitors and other nodes.

## 2.25.2

### Fixed
- **Peers Checked `smtp://` Targets as Web Pages**: A peer stored the `smtp://` targets it mirrors with the type `http` (only http/tcp/ping were accepted), so it checked `smtp://chatmail.uk` with an HTTP request, always got DOWN and reported it in telemetry, making the main node ask all peers again and again. The type is kept now; mirrored targets stored wrongly are fixed at start and their false DOWN is forgotten.
- **Ping in Docker Desktop**: Docker Desktop's network proxy (macOS / Windows) drops ICMP replies as soon as several echoes are in flight: 68% lost with 5 targets at once, 89% with 20, 17% even one at a time next to the running bot, against 0% on a Linux host. A home node there voted degraded (`loss 80%`) and DOWN (`Timeout`) on most ping targets. A node in Docker Desktop (kernel `linuxkit`) now abstains on ping targets, like a node without ICMP, and logs why once; `PING_ON_DOCKER_DESKTOP=1` checks them anyway.
- **Reports of Unstable Nodes Started a Vote Every Two Minutes**: A node marked unstable has its votes masked, so the target stayed UP and the node's next telemetry report started another vote: the main node asked all peers about 450 times an hour (each time encrypted mail to every peer, the Delta Chat core at 10-65% CPU). When a vote that a report started finds the reporter's vote masked as unstable, its reports of that target are ignored for 30 minutes. A reporter whose vote counts is still heard, so a target only one node fails still becomes DEGRADED after two reports.
- **Private Addresses at a Peer**: A name resolving to a private address on a peer (split-horizon DNS at home, a VPN) made the peer vote DOWN with "Target blocked". The peer abstains now in cross-check answers and mirrored targets; the node's own monitors still show the error.

## 2.25.1

### Fixed
- **IPv4 Fallback Did Not Happen After a Failed A Query**: The A and AAAA queries run together and their answers were cached for the record TTL. When the A query failed (timeout, SERVFAIL - seen from a home resolver) and AAAA answered, only the IPv6 address was cached; an HTTP check over a broken IPv6 then failed with `Connect call failed ('2a01:...')`, and the IPv4 recheck found no IPv4 in the cache and treated the host as IPv6-only, so the node voted DOWN (a partial outage notice for `delta.chat`). A partial answer (one query failed, not "no such record") is now cached for 30 s only, and the IPv4 recheck resolves the host again once when the cached answer has no IPv4.
- **Degraded Paths Need 3 Bad Series Over 3 Minutes**: A node that is a few ms from its targets voted degraded after a single short spike (2 ms usual, 107 ms once, on two targets at the same moment - its own uplink, not the paths). A node now calls a path degraded only after 3 bad ping series in a row spanning at least 3 minutes; checks asked for by peers count, but cannot shorten the time. Until then the check stays UP and its details show the slow round trip (`178 ms, usual 4 ms`). With the 2 quorum confirmations a DEGRADED notice now takes about 5 minutes.

## 2.25.0

### Changed
- **The server runs releases, not the tip of `main`.** `update.sh` deploys the newest `vX.Y.Z` tag, so a merge into `main` reaches the server only once it is released; several PRs can go out together. `UPDATE_REF` in `.env.local` pins a release (`UPDATE_REF=v2.24.0` - a rollback; empty again = newest) or follows a branch as before (`UPDATE_REF=main`). A release tag moved on GitHub or Forgejo makes the update fail instead of deploying the changed code. Errors that stopped the script with a message (both remotes unreachable, an unknown `UPDATE_REF`) now also ping the healthcheck's `/fail`, not only failed commands. The script now runs as one function, so the `git reset` that rewrites `update.sh` cannot confuse the running copy.
- **Releases are published by a tag** (new `.github/workflows/release.yml`): pushing `vX.Y.Z` checks that `bot.py` has that version, creates the GitHub release with the version's section of this file as its notes (an existing release is left alone), then sends the ntfy notification and the `bot-updated` dispatch to `hass-addons-deltachat` (now with `"version"` in the payload). Both used to go out on every push to `main` (`uptime-changelog.yml`, removed), so Home Assistant users got unreleased code.
- Releasing: merge, then `git tag -a vX.Y.Z -m "..." <commit> && git push origin vX.Y.Z`.
- **Upgrading:** tag `v2.25.0` right after merging this. Until then the new `update.sh` would deploy `v2.24.0`, which still has the old script that follows `main` - and the server would switch back and forth on every run.

## 2.24.0

### Added
- **Degraded Path Detection for Ping Monitors**: A ping check sent a single echo, so a target behind a lossy or congested path (2026-10-24: 50-80% loss and 550 ms instead of 60 ms from a home connection to a relay, due to a bad peering on the way) was simply UP. A ping check now sends 5 echoes 200 ms apart (about 3 s at most) and reports the median round trip. With 2 or more lost, or a median at least 3 times this node's usual round trip for that address and 100 ms above it, the check is DEGRADED: the target is reachable, so it is not DOWN, but the node votes 🟠 degraded. In quorum chats one degraded vote makes a DEGRADED notice (never an incident or downtime), and the vote line tells why: `🟠 HOME (561 ms, loss 80%, usual 60 ms; trace: +589 ms between hop 6 ... and hop 7 ...)`. The usual round trip is learned from healthy checks only and stored in the new `ping_baselines` table. The `trace:` hint comes from one `traceroute` of the degraded path (cached 15 min, run in the background, so it arrives with the confirming vote) and names the link where the round trip rises most. Degraded results travel in cross-check answers and telemetry, so a peer whose own path is bad (e.g. a node at home) triggers the vote. Nodes that degrade 5 or more targets alone count as unstable like nodes that fail them. The Docker image now includes `traceroute`.
- **Automatic Account Creation**: `serve` without a configured account no longer exits with "There are no configured accounts to serve". The bot asks the core (`init_transports`, core 2.62+) to create an account on the fastest chatmail relay of its built-in list; the core adds further relays in the background. `bot.py init <addr> <password>` and `bot.py init DCACCOUNT:server.tld` still choose the account explicitly.

## 2.23.0

### Added
- **SMTP / STARTTLS Monitors (`smtp://host[:port]`)**: A `host:25` TCP check only showed that the port is open. An `smtp://` monitor talks to the server like a sending mail server: greeting `220`, `EHLO`, `STARTTLS` must be offered, TLS handshake with the certificate verified against trusted CAs and the target host name, `QUIT`. It is DOWN with the reason (`SMTP: STARTTLS not offered`, `SSL: certificate has expired`, `SSL: Hostname mismatch, ...`, `SMTP: greeting 554 ...`) - exactly what makes MTA-STS senders (`mode: enforce`) stop delivering. Port 25 is the default, 587 works the same way, 465 uses implicit TLS. The certificate expiry is tracked like for HTTPS (alerts at 7 / 3 / 1 days, countdown in `/list`, `/ping` and on the dashboard). `/ping smtp://host` shows the certificate too. The session ends with `QUIT`, so the server logs an ordinary connection (`ehlo=1 starttls=1 quit=1`) and fail2ban does not count it. `SMTP_EHLO_NAME` sets the `EHLO` name (default: the host's FQDN, or `localhost`).
- **Peer Capability `smtp_check`**: `smtp://` targets are only sent for cross-checks to peers that announce it, so older nodes neither vote on them nor make `/ping` wait for their timeout.

### Fixed
- **`/probeignore *:25` Covers `smtp://` Targets**: The ignore patterns now know the default SMTP port, so a node with outbound port 25 blocked can abstain on `smtp://host` monitors with the same pattern as on `host:25` TCP monitors.

## 2.22.2

### Fixed
- **Admin Notifications Were Not Delivered**: The admin chat was created with `create_contact(admin address)`, which gives the address-only contact. Current cores only send encrypted, so every admin notification (probe offline, unstable node, paused chats) failed with `e2e encryption unavailable`. The bot now finds the admin's contact with their key (the fingerprint saved by `/initadmin`), sends to the 1:1 chat with that contact and replaces a cached admin chat that pointed elsewhere. The "admin" peer share scope uses the same contact, so groups the admin is in are recognized again.

## 2.22.1

### Fixed
- **1:1 Chats Paused by Mistake**: The chat audit of 2.22.0 treated every 1:1 chat as "bot removed from the group": the core reports `self_in_group = false` for 1:1 chats (and for channels the bot sends), although the bot can write there. All monitors of private chats, including the admin's, were paused at start. Only groups are checked for membership now; chats paused by mistake resume at the next audit (at start).

## 2.22.0

### Added
- **Monitors of Chats the Bot Left Are Paused**: When the bot was removed from a group, the chat was deleted or a 1:1 contact blocked the bot, its monitors were still checked every minute and shared with peers, so every node in the mesh kept checking them, and any alert failed to send (one node checked 4 monitors of two groups it had left in August and October). Every hour, and at start, the bot now asks the core whether it can still write to each chat with monitors. If not, the chat's monitors are paused: not checked, not alerted, not shared with peers (their copies expire there within a day), and its ongoing incidents are no longer updated. If the bot is added back, they resume with all settings. After 30 days they are deleted together with their history and incidents. The admin gets a notice for each step, and `/peers` shows how many chats are paused.

## 2.21.0

### Added
- **Unstable Nodes Do Not Flood Chats with Partial Outages**: A node whose own network has trouble fails many targets at once that the other nodes reach, and each became a separate "Partial Outage" notice: in one week a home node caused 97 and another node 104, mostly in bursts of 14–29 targets within two minutes. A node that fails 5 or more targets within 5 minutes alone (at least two other nodes reach them, and DOWN is the minority) is now marked unstable for 10 minutes, extended while it keeps failing. Its DOWN votes abstain, partial outage notices it alone caused that are still waiting to be sent are dropped (and their "resolved" notices too), and vote lines show `⚪ RU (node network unstable, not counted)`. The admin gets one notice when a node becomes unstable and one when it is stable again. Outages that most nodes see are reported as before.

### Fixed
- **Misleading IPv6 Error for Dual-Stack Hosts**: When all connection attempts of an HTTP check failed, aiohttp reported only the last one, often an IPv6 address (`Connect call failed ('2a06:98c1:...', 443)`), so a node looked like it had an IPv6 problem while IPv4 had failed as well. The check is now repeated over IPv4 only: if that works the target is up, otherwise the error shows both families (`IPv4: Timeout · IPv6: Connect call failed`).

## 2.20.0

### Added
- **Slower Checks for Long Outages**: A resource that stays down was checked at its normal interval for up to 30 days, and every peer kept checking it every minute: DNS queries, retries and peer votes for a target nobody waits for. Now checks slow down the longer it is down: every 5 minutes after 1 day, every 15 minutes after 7 days, every hour after 14 days (never more often than the resource's own interval). A recovery is noticed within that time and the normal interval applies again. `/list`, incident messages and the 7/14-day notices show the slower interval (`🐢 checked every 15 min`).
- **Peers' Targets Slow Down Too**: Targets mirrored from a peer had no limit at all: a peer whose user never removed a dead resource made every node check it every minute, indefinitely (a domain gone for 50 days caused about 12 DNS queries a minute on each node). Each node now tracks how long a mirrored target has been down for itself and applies the same steps, then checks it only once a day after 30 days.

### Changed
- **Stale Notices and Auto-Cleanup Count Uptime, Not Continuous Downtime**: The 7-day notice, 14-day warning and 30-day removal counted from the last status change, so a single short "up" (a flap, or a peer that could still reach the target) restarted the count and a dead target could stay monitored forever. A resource is now unreachable for N days when its uptime over the last N days is under 1%, as the README already described ("0% uptime for 30 days").
- **Auto-Cleanup Always Warns First**: A resource is removed at least 3 days after the 14-day warning was sent, also for resources that already qualify when this version starts.
- **Notices Do Not Repeat After a Flap**: Stale notices were reset by any recovery, so a flapping target would get the 7-day notice again. They now start over only after a resource has been up for a full day.

## 2.19.1

### Added
- **Why a Node Failed, in Vote Lines**: Partial outage notices, incident messages, the status page and the quorum log showed only which nodes could not reach a target (`🔴 🇮🇹 · 🟢 🇩🇪 (57ms)`), although every node already reports its error. The reason is now shown next to the node: `🔴 🇮🇹 (Timeout)`, once for all nodes when they failed the same way (`🔴 DE, RU (Timeout)`). A timeout points to the network between node and target, `Connection refused`, SSL or HTTP errors to the service itself. Long aiohttp errors are shortened (`SSL: self-signed certificate`, `Connection refused`, no `[Errno N]`), at most 60 characters.

### Fixed
- `test_batch_request_is_answered_in_one_message` failed now and then: its mock answered by call order while the checks run concurrently.

## 2.19.0

### Added
- **Paced outbox for everything the bot sends** (`outbox.py`): chatmail relays allow each sender 60 messages a minute with a burst of 10 and answer `450 Too much mail` above it; the core retries, the retries count too, and alerts arrive minutes late. Measured on the relay the bot sends ~2.3 messages a minute normally, but an outage across all 14 chats with 3 peers came to an estimated 80-115 in the first minutes (new incidents, live edits every 15-60 s, cross-checks both ways). Now every message, edit and reaction goes through one queue:
  - **Token bucket** of 50 a minute with bursts of 5 (headroom for what the core sends itself), in one sending thread.
  - **Priorities**: alerts (new and resolved incidents, status changes, SSL, stale reminders, partial outage notices, admin notifications) → command replies and reactions → duration-only incident refreshes → peer protocol (cross-checks, hello) → telemetry. Same priority: arrival order.
  - **Merging**: a job with the same key as a waiting one replaces it, keeps its place in line, takes the more urgent priority, and goes out once with the newest content - the incident message (by incident), the reaction on one message (`⏳` still waiting is replaced by `☑️`), telemetry to one peer.
  - **Expiry**: cross-check requests and answers that waited past the time the other side waits for them are dropped without using a send token; queued telemetry expires after 2 minutes (the next one replaces it anyway).
  - The minute summary in the log shows a backlog: `outbox waiting 12 (alert 2, peer 10)`.

### Changed
- **Incident messages are queued per incident**: the message id is read when the job runs, so an incident whose first message is still waiting gets one message with all monitors that failed meanwhile; an outage that ended before its first message went out still gets the resolved message (before: nothing, if the first send had failed). Telemetry bookkeeping (which status changes a peer already got) now happens only after the message really went out.
- **Live incident edits every 5 minutes** (hourly after a day) instead of every 15 s / 30 s / 1 min in the first hour. Status changes are still edited in right away, as alerts; the message shows the start time.

## 2.18.1

### Fixed
- **Ping Checks DOWN on Nodes Without Raw Sockets**: On hosted containers without `CAP_NET_RAW` and without a `ping` binary (seen on the Botkeep.cloud node), aioping could not open its raw socket and the fallback failed with `[Errno 2] No such file or directory: 'ping'`, so every ping target was reported DOWN from that region. Ping now falls back to an unprivileged ICMP datagram socket ("ping socket", allowed by `net.ipv4.ping_group_range`, which Docker opens to all groups), which needs neither. Works over IPv4 and IPv6.
- **No Way to Ping Is "Not Checked", Not DOWN**: If a node has no raw socket, no ping socket and no `ping` binary, its ping checks return "Ping not available on this node" and are skipped like IPv6 targets on a node without IPv6 (⚪ in `/ping`, abstains in peer votes, no alert). A warning is logged once.

## 2.18.0

### Added
- **`/probeignore` Accepts Hosts and Patterns**: A node that cannot reach whole groups of targets (a residential ISP blocking outgoing port 25, a domain blocked in its region) had to ignore every target one by one, exactly as written, and every new such target raised a partial outage notice again. An entry can now be:
  - a target as shown in alerts: `https://nine.testrun.org/` (with or without the trailing slash), `dnd.wb.ru:25`;
  - a host: `nine.testrun.org` — every target on it (HTTP, TCP ports, ping);
  - a pattern with `*`, matched against the target, its host and its host:port (HTTP/HTTPS with their default port): `*:25` (all SMTP port checks), `*.testrun.org`, `*:443`.
  Matching targets are no longer probed or reported by this node, and it abstains (`skip`) when peers vote on them, also for targets added later. Entries are case-insensitive; adding one reports how many mirrored targets it matched.

### Changed
- `/probeignore example.org` (no scheme) now ignores the host with all its targets instead of only `https://example.org`. Existing entries keep working.

## 2.17.2

### Fixed
- **Renamed Nodes Kept Their Old Names on Peers**: Since 2.12.0 the `node_name` in a peer's messages was ignored (the sender was only identified by address then), and the stored name changed only with a new HELLO, which `/nodename` does not send. A node renamed with `/nodename` therefore stayed under its old name in votes, alerts, `/ping` and status pages of its peers. Peers are now bound to their key, so a key-verified peer's announced name (in telemetry and cross-check messages) is taken over, together with its cached measurements. It is refused if it is this node's name or another peer's name (case-insensitive), so a peer cannot pose as a different node.
- **`/nodename` Moves This Node's Cached Measurements** to the new name and sends telemetry on the next scheduler tick, so peers see the new name within seconds instead of up to 2 minutes.
- **Partial Outage Nodes Not Cleared**: When the nodes that could not reach a DEGRADED target stopped answering, its partial outage was updated with an empty list of nodes; the last known nodes are now kept.

## 2.17.1

### Fixed
- **Same Monitor Checked Twice in a Row**: The scheduler's cached monitor rows (refreshed every 10 s) could be re-read from the database while a long check was still running (retries, peer votes: up to a minute) and still carry the previous `last_checked`, so the same check started again seconds after it finished, with the old status. Seen on de2 as two "DOWN -> UP" transitions 3 s apart. The scheduler now also remembers when each check finished.

## 2.17.0

### Added
- **Quorum Also When Only Peers See the Failure**: In 2.16.0 the vote started only when this node's own check failed, so a target this node reached but most other nodes did not (e.g. blocked in one country, broken routing) raised nothing. Now, when a peer's telemetry reports a target DOWN (a result at most 5 minutes old) that is UP here, in a `quorum` chat, the target's next regular check asks all peers and votes: most nodes cannot reach it → 🔴 DOWN; some cannot → 🟠 DEGRADED after two votes (about two telemetry rounds). Peers are asked about such a target at most once per 2 minutes, however many of them report it.
- **Status Page**: DEGRADED monitors are shown in orange with their last vote (`🔴 RU · 🟢 DE (40ms), IT (9ms)`), the header says "N Service(s) Unreachable From Some Regions" when nothing is down but something is degraded, and a "Partial Outages" section lists recent ones (ongoing and ended, with the nodes that could not reach the target).
- **`/events` and `/history <id>`** list partial outages too, marked as not counted as downtime. `/events` no longer says only "No incidents" when there were partial outages.

### Changed
- In quorum results the check error and the vote are separated by " — " instead of nested parentheses, e.g. `timeout — Unreachable from 🇩🇪 DE, 🇷🇺 RU; reachable from 🇮🇹 IT`.

## 2.16.0

### Added
- **Quorum Alerting (`/alertmode quorum`, default for every chat)**: Whether a target is down was decided by this node alone; peers' cross-check answers were only appended to the error text. A problem on this node's own network raised a full DOWN incident even when every other node reached the target. Now, when a target fails here (after the usual two retries and the host connectivity check), this node and its live peers vote:
  - more than half of the voting nodes cannot reach it → 🔴 **DOWN**, an incident as before;
  - some, but not most, cannot reach it → 🟠 **DEGRADED**: a notice in the chat ("Partial Outage"), no incident, not counted as downtime. Entered and left only after two consecutive votes, so a single flap does not notify;
  - fewer than two voters (no live peers, no answers, monitor not shared by `/peershare`) → this node decides alone, as before.
  Votes are per node (RU and RU2 count separately). Offline peers, peers that cannot check the target (IPv6) and peers that `/probeignore` it abstain.
- **Who Can Reach It, in Every Alert**: Incident messages, `/list` and DEGRADED notices show the vote, e.g. `🔴 DE, RU, RU2 · 🟢 IT (196ms)`. The answers are also kept for monitors in `local` mode.
- **`/alertmode [quorum|local]`**: Per chat. `local` keeps the previous behaviour. Without arguments it explains the current mode, how many nodes vote and the majority needed, and warns when the chat's monitors are not shared with peers.
- **Partial outage history**: DEGRADED periods are recorded (`partial_outages`) for the status page and history in the next release.

### Changed
- **`/probeignore` Targets Abstain in Cross-Checks**: A node that ignores a target (e.g. blocked in its region) used to answer cross-checks for it with `down`. It now answers `skip`, so it does not vote.
- **Offline Peers Are Not Asked**: Cross-checks skip peers marked offline instead of waiting for them to time out.
- **DOWN/DEGRADED Targets Ask Peers Less Often**: While a target stays down or degraded and this node's own result does not change, peers are asked again at most every 2 minutes (every 10 minutes after the first hour), not on every check. Retries are no longer repeated every minute for DEGRADED targets.
- `/status` shows degraded monitors and the alert mode; `/list` shows 🟠 DEGRADED.

### Upgrade Notes
- Chats switch to `quorum` automatically. Run `/alertmode local` in a chat to keep the old behaviour.
- Quorum needs peers: with none (or none live) nothing changes. Monitors outside `/peershare` are decided locally.
- Nodes on older versions still vote (they answer cross-checks); only the `/probeignore` abstention needs this version on the ignoring node.

## 2.15.0

Ready for 1000+ monitors. Measured on de2 (148 monitors) the bot used 1.5 % of one core, and a local benchmark put the bot's own work at about 0.15 ms of CPU per check (plus 1-3 ms for a TLS handshake), so CPU is not what limits it; the changes below address what does.

### Changed
- **Hung targets no longer block the queue**: a `HEAD` request that times out (or cannot connect: refused, DNS, certificate) is no longer repeated as `GET`, which held a check slot for a second full timeout. Up to 200 checks run at once instead of 50 (`CHECK_CONCURRENCY`; HTTP connection pool 250, since aiohttp counts the wait for a pooled connection against the timeout), and `docker-compose.yml` raises the open-file limit from 1024 to 8192. 300 targets that accept connections but never answer: 131 s before, 21 s now - before, they delayed every other check past its one-minute interval.
- **Batched peer cross-checks**: failing monitors found within 5 seconds are sent to each peer in one `[UPTIME_PEER_CHECK_BATCH_REQ]` message (up to 100 targets, identical targets once), answered with one `[UPTIME_PEER_CHECK_BATCH_RESP]`; the peer runs them 20 at a time. Before, each failing target sent a message to every peer and got one back - 600 mails per peer a minute for 300 failing targets, far over the relays' 60 messages a minute. Bots announce support with `caps: ["batch_check"]` in telemetry and check messages; until a peer has announced it, it gets the old one-target requests, so mixed versions keep working. Answers are only accepted from the chat the batch went to; URLs are taken from the request, the peer's answer only fills positions; refused targets keep their position as "Target refused".
- **Telemetry with changes first**: with more than 200 targets per peer, each message starts with the targets whose status changed since the last one and fills the rest by rotation over the whole list, so a status change reaches peers within 2 minutes even with 1000+ monitors (before: up to 10 minutes). 200 per message stays, as receivers take no more.
- **Quiet logs**: `Check result` lines are INFO only for DOWN results and status changes, routine UP results and `Triggering N target checks` are DEBUG, and a summary is logged once a minute: `Checks in the last 60s: 148 (146 up, 2 down, 0 skipped), avg latency 87 ms, slowest … ; running now: 3`. At 1000 monitors the per-check lines alone filled Docker's 30 MB log rotation in 2-3 hours.
- **One DB transaction per check**: the status of every monitor of a target and the local peer measurement are written together (`database.record_check_results`) instead of in 2+ transactions. Results are still written right away: deferring them would let the scheduler re-read an old `last_checked` and run the same check twice.

## 2.14.0

### Added
- **IPv6 targets**: `/ping` and `/add` accept IPv6 addresses - `2a00::1` or `[2a00::1]` (ICMP ping), `[2a00::1]:443` (TCP; with a port the address goes in brackets, as in URLs, because `2a00::1:22` is itself a valid address). Addresses are stored normalized (compressed, lowercase). Private, link-local and loopback IPv6 addresses stay blocked.
- **`/ping -4` / `/ping -6`**: check a name only over IPv4 / IPv6, like `ping -4/-6`. The flag is sent to the other regions too (older peers ignore it and check either family); a name without an address of that family gets "has no IPv6 address". The `/add` hint is left out, since monitors have no family setting; `/add -6` explains to add the address itself.

### Fixed
- **IPv6 address read as host:port**: `/ping 2a00:da00:f443:e900::1` was parsed as a TCP check of `2a00:da00:f443:e900:` on port 1 and failed with "Name or service not known".
- **No IPv6 on a node is not an outage**: before connecting, the bot asks the kernel for a route to each IPv6 address (a UDP `connect()`, which sends nothing). Unroutable IPv6 addresses are dropped, so a host with A and AAAA records is checked over IPv4 instead of failing with `[Errno 101] Connect call failed ('2a00:…', 22)`. An IPv6-only target on such a node is skipped - no retries, no peer cross-check, no alert, status unchanged - and `/ping` shows ⚪ "Not checked" with the verdict of the other regions. Peers answer such requests with status `skip` (shown as ⚪). `/add` of an IPv6 target warns when this node has no IPv6.
- **TCP error of the preferred address**: when every address of a host fails, the error of the first one (IPv4 first) is reported instead of the last one.
- **Peer measurements of IPv6 targets**: check responses were classified as TCP whenever the target contained ":", so IPv6 ping targets were dropped as unsafe; the type now comes from the same parser as `/add`.

## 2.13.0

### Changed
- **Peers Identified by Key Fingerprint, Not Address**: Since Delta Chat 2.61 a bot can have several relays and sends from whichever one is reachable. Peers were stored and matched by email address, so as soon as a peer switched relays (e.g. `ruptimebo@chat.gluek.info` → `ruptimebot@chatmail.uk`) its telemetry, cross-check requests and answers were dropped as coming from an "untrusted sender", although they arrived end-to-end encrypted, from the same key, in the same 1:1 chat. Each peer now stores its OpenPGP fingerprint:
  - taken from the invite when adding a peer with `/addpeer <link>`, from an encrypted `HELLO` when a bot pairs with an `/invitepeer` token, or from the first encrypted message for existing peers;
  - incoming peer messages are matched by fingerprint first; the stored address and 1:1 chat follow the peer, and probe targets it mirrored to this node move with it;
  - once a key is bound, a message from the peer's address signed by another key (or unencrypted) is rejected, which is stricter than the address check before.
- **Cross-Check Answers Matched by Chat**: Answers are expected from the 1:1 chats the request was sent to instead of from the addresses, so a peer answering via another relay is still counted.
- **`/peers` Shows Keys, `/rmpeer` Accepts Them**: `/peers` shows the first 16 hex digits of each peer's key (or "not bound yet"). `/rmpeer` accepts the current address, the full fingerprint or a unique prefix of at least 8 hex digits.
- **Re-adding a Known Bot**: `/addpeer <link>` for a bot whose key is already a peer updates that peer instead of creating a second entry.

### Upgrade Notes
- No action needed. Existing peers are bound to their key on their first encrypted message: in their 1:1 chat (also when they already send from a new address) or from their stored address. Peers that switched relays before this release recover on the next telemetry round (every 2 minutes).
- All nodes should run 2.13.0: an older node still drops this node's messages once this node sends from another relay.

## 2.12.1

### Added
- **MIT License**: the project is now licensed under MIT (`LICENSE`).

### Fixed
- **Crash Risk in DNS Pinning**: 2.12.0 created and closed a new aiodns/pycares resolver for every lookup. Queries cancelled by a timeout were torn down mid-flight, and pycares destroys channels in a background thread that can crash the interpreter at shutdown (the test run on `main` ended with SIGBUS, exit code 135, after the PR run had passed). Lookups now share one long-lived resolver per event loop, which is how aiodns is meant to be used.
- **Tests Made Hermetic**: Some peer and redirect tests performed real DNS queries, which only happened in CI (where the network is reachable). All tests now stub DNS, and CI runs with `-X faulthandler` so a native crash prints a traceback.

## 2.12.0

### Security
- **No More Automatic Peering**: Any Delta Chat user could send a `[UPTIME_PEER_HELLO]` message to the bot, be added as a peer automatically and from then on receive every monitor of every chat every 2 minutes. An unknown bot is now only accepted as a peer if it presents a single-use token from `/invitepeer` (valid 24h); the admin is notified when that happens. `HELLO_ACK` is only accepted from bots the admin added. Without a token, both admins have to run `/addpeer` for each other.
- **Peer Messages Only From Peers**: `CHECK_REQ`, `CHECK_RESP` and `METRICS` were processed from any sender, so anyone could make the bot probe arbitrary hosts, plant up to 200 probe targets per message and inject fake per-node results into public status pages. They are now accepted only from configured peers, in a 1:1 chat and end-to-end encrypted (padlock). The sender is taken from the Delta Chat contact only; `sender_email` and `node_name` in the payload are no longer trusted.
- **Cross-Check Responses Bound to Requests**: A response is only accepted for a pending `req_id`, from a peer the request was sent to, once per peer. Request IDs are now 96-bit.
- **Controlled Disclosure (`/peershare admin|all|none`)**: Telemetry and cross-check requests now include only monitors from chats the administrator is a member of (`admin`, default). `all` restores the previous behaviour, `none` shares no local monitors. Monitor names are no longer sent. `/ping` from non-admin users reaches peers only with `all`.
- **No Relaying of Mirrored Targets**: Targets one peer asked this node to probe are reported back only to that peer instead of being forwarded to every other peer (and from there further across the mesh). Each peer can make this node probe at most 200 targets; `/rmpeer` removes the targets mirrored from that peer.
- **SSRF via Redirects**: HTTP checks and `/ping` title fetches followed redirects without re-validating them, so a public URL could redirect the probe to `127.0.0.1` or cloud metadata addresses. Redirects are now followed manually (at most 10) and every hop is checked by the SSRF filter.

- **DNS Rebinding Protection**: Targets were validated with one DNS lookup and then connected to after a second, independent lookup, so a hostname could answer with a public address during validation and with `127.0.0.1` or a cloud metadata address at connect time. All probe connections (HTTP checks, redirects, TCP, ping, SSL expiry, `/ping` title fetch) now go through one resolver that checks every address and pins the validated answer for the record's TTL (clamped to 30–300 s, 60 s when the TTL is unknown). After expiry the new answer is validated again. HTTP checks use a custom aiohttp resolver; TCP, ping and SSL checks connect to the validated IP; the title fetch connects to the pinned IP with the original hostname for SNI and no longer uses environment proxies. DNS is now resolved asynchronously (aiodns, falling back to the system resolver for `/etc/hosts`) instead of blocking the event loop on every check.

### Fixed
- **TCP Targets With IPv6 Literals**: `[::1]:22` style targets were not recognised as IP literals by the SSRF filter.
- **SecureJoin Peers With Unknown Address**: A peer stored under the `peer_<chat>@securejoin` placeholder never matched incoming messages. The placeholder is now replaced with the real address on the first message in that chat.

### Upgrade Notes
- Existing peers keep working. Pairing with a new bot requires the `/addpeer ... token=...` command printed by `/invitepeer` (or `/addpeer` on both sides).
- Unencrypted peer telemetry is dropped. Bots exchange keys during the HELLO handshake, so this only affects peers on classic email providers without Autocrypt.
- If you relied on peers seeing monitors of all chats, run `/peershare all`.

## 2.11.1

- **User-Agent No Longer Contains "Bot"**: HTTP checks now send `Delta Chat Uptime Monitor/<version> (+https://git.gluek.info/gluek/deltachat_uptime)` instead of `DeltaChat-Uptime-Bot/...`. Hiddify Manager (and other services that block crawlers) answered `400 Bad Request` to any User-Agent containing "bot", so working subscription links showed as down while they opened fine in a browser.

## 2.11.0

- **`/transports` Shows the Relay Actually Used for Sending**: Since core 2.61 the core sends through the relay that last worked and switches only when it cannot connect, so the main address (`configured_addr`) says nothing about where mail goes out. `/transports` now lists relays in the order the core tries them, with the current sending relay first, shows the core's send queue (waiting messages and retries) and outgoing status, and per relay the incoming status, when the last message arrived, mailbox storage usage (⚠️ from 80%) and when it was added. The sending order and queue are read from the core's account database (read-only); the report is built by the shared `transports_view.py`.
- **Removed Misleading Per-Relay Sent/Received Counters**: They credited every message to `configured_addr` (or, in some places, the wrong address), so the numbers and "last sent" dates were wrong once the core sent through another relay. Counting them also cost extra RPC calls per message. The `transport_stats` table is left in place but no longer updated.

## 2.10.0

### Removed
- **Bot-Side Relay Failover**: Removed the `MSG_FAILED` failover handler and the resilient-send `send_msg` patch. Both switched `configured_addr` and called `resend_messages`, but since Delta Chat core 2.61 the SMTP relay is no longer chosen by `configured_addr`: the core tries the newest relay first and falls back to the next one if a relay is unreachable. The old logic could no longer switch relays and only caused delayed duplicate resends.

### Changed
- **`/setprimary` and `/resilient` Deprecated**: Both commands are disabled and only reply with an explanation of how the core picks relays now. They are removed from `/help` and the README.
- **`/transports` Sending Order**: Relays are listed newest first, in the order the core tries them for sending, instead of marking `configured_addr` as "Used for sending".
- **Core Requirement**: `requirements.txt` now requires `deltachat-rpc-server>=2.62.0`.

## 2.9.7

### Fixed
- **`update.sh` Deployed the Wrong Branch**: Branch detection took the first remote branch in alphabetical order, so a leftover PR branch such as `origin/claude/...` sorted before `origin/master` and was deployed instead (and new `master` commits were reported as "Already up to date"). It now follows the checked-out branch, falling back to `main`/`master`.

## 2.9.6

### Changed
- **Private `/help` in Groups**: A plain `/help` sent in a group chat is now answered in a private 1:1 chat with the sender instead of the group, so several bots don't flood it with help texts (the reply ends with a note on how to show it in the group). Addressed `/help@uptime` is still answered in the group. Previously a plain `/help` was answered in the group, or silently ignored when other bots were present.

## 2.9.5

### Fixed
- **False SSRF block for hosts with Yggdrasil IPv6 records**: Domains publishing an AAAA record in the Yggdrasil mesh range (`200::/7`, e.g. `cm1.wwire.su`) were rejected with "Target blocked: internal or private network address", because Python's `ipaddress` flags that range as reserved. Yggdrasil addresses are now treated as routable, while other reserved ranges stay blocked. IP checks are consolidated in a new `_is_blocked_ip()` helper.

## 2.9.4

### Security
- **SSRF & DNS Rebinding Hardening**: Added DNS resolution check in `is_safe_target_url()` ensuring domains resolving to loopback, private, link-local, cloud metadata, or reserved ranges are rejected. Blocked `.local`, `.internal`, `.lan`, `.localdomain` suffixes. Added SSRF validation to `/add`, `fetch_html_title`, and `run_single_check`.
- **Request Body Limits & Rate Limiting**: Added `client_max_size=256KB` on web server and sliding-window rate limiting on public web endpoints with HTTP 429 `Retry-After: 60`.
- **Dependency Pinning**: Pinned dependencies to secure ranges in `requirements.txt`.

## 2.9.3

### Added
- **Auto-Memorization of GET Method on HTTP 405 (Method Not Allowed)**:
  - When a target server responds with `405 Method Not Allowed` to a lightweight `HEAD` probe (common on GoToSocial, Mastodon, and specialized web frameworks that disallow HEAD on root or API endpoints), the bot now automatically remembers `GET` as the preferred method for that monitor and URL.
  - Persisted to database via new `http_method` column in `resources` and `probe_targets` tables, and synchronized with active in-memory scheduler caches.
  - Subsequent minute checks bypass the `HEAD` attempt and directly issue `GET` requests, eliminating redundant `405` error log entries on target servers and halving network overhead for those endpoints.

## 2.9.2

### Fixed
- **Persistent SQLite Writer Connection & Elimination of Continuous Disk Writes**:
  - Resolved root cause of continuous disk I/O (~500 kB/s on Linux ext4 / `jbd2` journal): SQLite in WAL mode defaults to connection-scoped `synchronous = FULL`, causing `fdatasync()` on every single commit. When combined with ephemeral per-operation database connections, every monitor check caused repeated WAL header synchronizations and ext4 journal commits.
  - Implemented a dedicated persistent writer connection (`_writer_conn`) and `_writer_transaction()` context manager under `_write_lock`, eliminating per-check connection open/close churn and reusing the connection across all database writes.
  - Enforced `PRAGMA synchronous = NORMAL;` across all reader and writer connections. In WAL mode, `NORMAL` guarantees full ACID durability and WAL crash-safety while eliminating `fdatasync()` during transaction commits, reducing fsync operations by >98% (from 400+ calls per 100 commits to 0 during commits).
  - Added `close_db()` lifecycle helper for clean connection teardown and test isolation.

## 2.9.1

### Fixed
- **Container Environment Compatibility (`socket.getprotobyname("icmp")` / `OSError: protocol not found`)**:
  - Added a defensive IANA protocol number fallback (`IPPROTO_ICMP = 1`, `IPPROTO_ICMPV6 = 58`) for `socket.getprotobyname` during `aioping` initialization, preventing startup crashes in minimal container base images lacking `/etc/protocols` (such as Debian minimal without `netbase` or minimal Alpine in Home Assistant Add-ons).
  - Widened `import aioping` and `import aiodns` exception handling to catch all `Exception`/`OSError` types, guaranteeing safe fallback to `/bin/ping` subprocesses if socket initialization fails for any reason.
  - Added `netbase` to `Dockerfile` dependencies to supply `/etc/protocols` out-of-the-box.

## 2.9.0

### Added
- **Native Async ICMP Ping (`aioping`)**:
  - Integrated `aioping` for native in-process ICMP echo requests, avoiding OS subprocess spawning overhead on ping monitors.
  - Implemented graceful fallback: automatically falls back to system `/bin/ping` subprocess if `aioping` is unavailable or if raw socket permissions (`CAP_NET_RAW`) are restricted.
- **Asynchronous DNS Resolver & 5-Minute DNS TTL Caching (`aiodns`)**:
  - Added `aiodns` integration with `aiohttp.AsyncResolver`, eliminating blocking system `getaddrinfo` calls from thread pools during routine HTTP/HTTPS checks.
  - Configured 5-minute DNS caching (`ttl_dns_cache=300, use_dns_cache=True`) across the shared monitoring session.
- **Deterministic Time Slot Staggering**:
  - Implemented uniform deterministic phase staggering (`(r_id * 11) % interval`) to evenly distribute monitor checks across 5-second execution windows, eliminating thundering-herd CPU/network spikes on bot startup and synchronized intervals without expensive hashing.
- **Concurrent Lock-Free SQLite WAL Reads (`_write_lock`)**:
  - Separated SQLite synchronization into a dedicated `_write_lock` for database mutations (`INSERT`, `UPDATE`, `DELETE`, batch updates, and pruning).
  - Unlocked all read-only queries (`SELECT`) with `_connect()` and `PRAGMA busy_timeout = 5000`, enabling parallel non-blocking reads across web status dashboards, commands (`/status`, `/list`), and background workers.
  - Maintained `_lock = _write_lock` alias for full backwards compatibility.

### Changed
- **Two-Tier HTTP Monitoring Strategy (`HEAD` -> `GET`)**:
  - For standard HTTP/HTTPS monitors without keyword assertions, the bot now issues a lightweight `HEAD` request first (transferring 0 body bytes and 0 CPU decode overhead).
  - Automatically falls back to `GET` reading at most 16 KB (`16384` bytes) if the server returns non-2xx/3xx (e.g. `405 Method Not Allowed`) or on connection errors.
  - When custom keyword assertions are configured, direct `GET` is used with body reading capped at 128 KB (`131072` bytes, reduced from 256 KB).
  - `fetch_html_title` buffer reduced from 64 KB to 16 KB (`16384` bytes).

## 2.8.0

### Added
- **Performance Indexes for SQLite**:
  - Added indexes on `downtime_events` (`went_up_at`, `(resource_id, went_down_at, went_up_at)`), `incidents` (`(dc_chat_id, status)`, `resolved_at`), `resources` (`(dc_chat_id, status)`, `url`, `status`), `peers` (`last_seen`), and `peer_measurements` (`last_checked`) to eliminate full table scans during checks, audits, and cleanup.
- **Dedicated Thread Pools for DB vs RPC**:
  - Introduced separate `db_executor` (for fast non-blocking SQLite operations) and `rpc_executor` (for Delta Chat JSON-RPC and SMTP network operations) via `run_db` and `run_rpc`, preventing slow email delivery from exhausting worker threads.
- **In-Memory Uptime TTL Cache & Batch Calculation**:
  - Implemented `_uptime_cache` with a 60-second TTL and `get_resources_uptime_30d` for single-query batch calculation across all monitors in a chat, eliminating N+1 query patterns on web status dashboards, `/list`, and `/status`.
  - Added cache invalidation on status transitions, resource deletions, and maintenance cleanup.
- **Batch Check Status Updates**:
  - Implemented `batch_update_resource_status` to commit grouped check results in a single transaction under the database lock.
- **Non-Blocking Check Concurrency Semaphore**:
  - Refactored `check_group_task` with `check_network_probe` to hold the concurrency semaphore only during physical network probes. Retry backoff sleeps (30s) and remote peer cross-checks now run without holding semaphore slots, preventing failing endpoints from starving healthy monitors.
- **Incident Sync Lock Pruning**:
  - Added `prune_incident_sync_locks` to automatically evict idle, unlocked chat incident synchronization locks, preventing unbounded in-memory dictionary growth over long operational periods.
- **Standardized Admin Authentication**:
  - Added standardized `get_admin_email`, `set_admin_email`, `get_admin_fingerprint`, `set_admin_fingerprint`, and `is_authorized_sender` in `database.py`.
- **New Unit Test Suite**:
  - Added `tests/test_database.py` covering schema indexes, batch uptime calculation, caching, status updates, and admin handling, bringing test coverage to 88 automated tests.

## 2.7.7

### Security
- **Credential Protection in `/addtransport`:**
  - Restricted `/addtransport` exclusively to private 1:1 chats with the bot, protecting passwords and chatmail tokens from accidental exposure in group chats.
- **Sanitized Command Error Messages:**
  - Sanitized exception disclosures across administrative commands (`/rmaccount`, `/addtransport`, `/rmtransport`, `/setprimary`, `/resilient`, `/invite`, `/addpeer`) to prevent internal system or credential leakages in chat replies.
- **Resilient Sending Concurrency Protection:**
  - Synchronized initial message queueing inside `resilient_lock` to eliminate data races with background transport failover workers.

### Performance & Optimization
- **Single Atomic Write for Status & Latency:**
  - Merged routine check latency and status updates into a single atomic SQLite transaction, cutting database disk write operations in half.
- **Shared HTTP Connection Pooling:**
  - Transitioned routine monitoring HTTP checks to a persistent shared `aiohttp.ClientSession` with connection pooling, DNS caching, and TCP keep-alive, significantly reducing socket and SSL handshake CPU overhead.
- **Buffered Transport Stats:**
  - Introduced in-memory buffering for transport send/receive statistics with periodic flushing (and automatic flush-on-read), eliminating per-message synchronous disk writes.
- **Scheduler Cache Optimization:**
  - Preserved resource schedule cache across active checks instead of invalidating it every 5-second tick, drastically reducing full-table database scans.
- **Automated Database Maintenance:**
  - Added scheduled pruning (`database.cleanup_old_records`) of resolved downtime events, closed incidents older than 90 days, and stale peer measurements older than 7 days.
- **Rate Limiting on Diagnostic Checks:**
  - Added a 15-second per-chat anti-spam cooldown on `/ping`, `/check`, and `/test` commands with administrator bypass to prevent resource exhaustion.

## 2.7.6

### Fixed
- **Home Assistant Display Name & Status Text Configuration:**
  - Added direct fallback reading of `/data/options.json` in `on_init` for `display_name` and `status_text`, ensuring custom display names configured in Home Assistant Add-on settings are always applied even if environment variables are not exported.

## 2.7.3
### Added
- **ASCII QR Code in Startup Logs:**
  - Render ASCII QR code directly into stdout on bot startup for easy terminal and container log onboarding.
  - Added line-buffering and explicit flushing for container environments (Docker, Home Assistant Add-on).

### Fixed
- **Relative Web Asset URLs for Ingress:**
  - Changed absolute `/icon.png` and `/favicon.ico` paths to relative (`icon.png`, `favicon.ico`) in both dashboard and index HTML templates so logos and favicons load correctly under Home Assistant Ingress reverse proxy paths.
- Set default `chatmail_qr` server (`dcaccount:https://chat.gluek.info/new`) for zero-configuration startup.

## 2.7.2
- Initial Home Assistant Add-on release.
- Home Assistant Ingress web dashboard integration on port 8081.
- Automatic account provisioning and ASCII QR code invite logging.
- Parallel multi-region cross-checks in `/ping`.
