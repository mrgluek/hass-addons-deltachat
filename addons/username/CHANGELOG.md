# Changelog

## 1.20.0

No `.env` change is needed. Existing names and links keep working.

### Added
- **Held Names**: a name its owner unlinks or renames is kept for the same key for 30 days (`NAME_HOLD_DAYS`), at most 5 per key (`NAME_HOLDS_PER_KEY`). A name the admin takes from somebody else is free at once.
- **`/names`** (admin, private chat) lists registered usernames, and `/unlink` takes several names at once.
- **Global Limits**: 40 commands a minute for all senders together (`COMMAND_GLOBAL_RATE_LIMIT`) and 30 newly taken names an hour (`NEW_NAMES_PER_HOUR`); the admin is not counted, nor is taking back a name your key still holds. The log says when a global limit is reached.
- **Unknown-Name Budget per Network**: after 100 unknown names in 10 minutes from one IPv4 /24 or IPv6 /48 (`NOT_FOUND_CLIENT_LIMIT`, `NOT_FOUND_CLIENT_WINDOW`), name lookups from it get 429 until the window has passed.
- **Optional Settings**: `ADMIN_DC_FINGERPRINT` is now passed to the container, and `PROXY_SECRET` lets the bot accept forwarded client addresses only from a proxy that sends it.

### Changed
- **Delta Chat Core 2.73.0**: `deltachat-rpc-server` is pinned to 2.73.0 (was 2.71.0).
- **Unlinking a Group Name**: when the member who registered it unlinks it, the invite link the bot issued for that group is withdrawn too, unless another name leads to the same group; the next `/link` issues a new one. The admin unlinking a name they did not register keeps the link.
- **New Names** that read like a reserved or registered name are refused (`-` and `_`, `0`/`o`, `1`/`l`/`i`; trailing digits for reserved names). Existing names are not affected.
- **Submitted Links** are stored with only the invite parameters, each once, and may be at most 1500 characters (`MAX_INVITE_LINK_LENGTH`).
- **`set_admin.py --reset`** also turns `/initadmin` off until a new admin is set with `set_admin.py`; `--fingerprint` and `--email` can be given in the same call.
- **Card Text in the README**: the Identicon and emoji badge are described as a memory aid; the fingerprint is what to compare.

### Fixed
- **Admin Names**: an admin `/link` no longer replaces the admin's other names, and the reply says which name was removed or changed hands.
- **API Schema Pages** (`/docs`, `/redoc`, `/openapi.json`) are off, so those paths behave like any other name.
- **QR Codes** are cached per link.
- **Card Files** are written to a private directory that is new at each start.
- **Release Workflow**: values are passed to scripts through the environment, the notification job runs without an extra container, and only the release job can write to the repository.
- **Docker Context**: log, lock and backup files in the repository directory are left out of the image.

## 1.19.4

### Changed
- **Group Name Permissions**: a group's username can be renamed or unlinked by the member who registered it and by the bot admin. Group usernames with no recorded key (registered before 1.19.0, or by the admin) are managed by the admin only; to hand one to a member, send `/unlink` in the group as admin and let the member send `/link <name>`. A change made by the admin with `/link` keeps the registering member's rights. `/help` and the README say who can do what.

## 1.19.3

Dependency update only; no bot code changed.

### Changed
- **Delta Chat Core 2.71.0**: `deltachat-rpc-server` is pinned to 2.71.0 (was 2.69.0). Core 2.71 removes the `is_key_contact` contact field; 1.19.2 already handles its absence. Tested with the real 2.71.0 wheel (unit tests and an rpc-server start).

## 1.19.2

Compatibility with Delta Chat Core 2.71, which removes the `is_key_contact` field of contacts. The core pin stays at 2.69.0; this works on 2.66 to 2.70 and 2.71+.

### Fixed
- **Contact Sync Without `is_key_contact`**: the sync read the field with a default of false, so on core 2.71 every claim was skipped and never re-verified or updated. A missing field now counts as a key contact (only an explicit `false` skips the contact); the fingerprint comparison still decides what is trusted.

## 1.19.1

Dependency updates only; no bot code changed.

### Changed
- **Delta Chat Core 2.69.0**: `deltachat-rpc-server` is pinned to 2.69.0 (was 2.66.0).
- **qrcode 8.2**: raised from 7.4.2.
- **CI**: `actions/checkout` 4 to 7 and `actions/setup-python` 5 to 7.

## 1.19.0

Fixes all 12 findings of the security and load audit of v1.18.3 (1 high, 5 medium, 6 low).

### Security
- **Admin Is a Key, Not an Address (H1)**: `_is_dc_admin` accepted anyone who wrote from the stored admin address, whatever key they had; the pinned fingerprint was only an alternative. Someone who registered the address after the admin gave it up got `/inviteurl` (every short link would redirect to their page), `/link`, `/unlink` and `/addtransport`. Now, once a fingerprint is stored, only that exact key is admin, and the address counts for nothing. Without a stored fingerprint, the admin address still bootstraps admin, but only with an encrypted contact whose key is pinned at once. `/initadmin` no longer tells strangers the admin address, no longer pins a key for someone who only knows the address and has no key, and cannot overwrite a fingerprint set with `set_admin.py --fingerprint`. Existing installs with address and fingerprint stored keep working without any step.
- **Claims Are Tied to the Claimant's Key (M1)**: `/link` in a private chat accepted any link and showed its name, address and type as verified. Now a non-admin link must carry the sender's own key; its address, relays and name are replaced with what the core knows about the sender (so `support@delta.chat` with your own key becomes your own address and name). In a group, non-admins can no longer supply a link: the bot uses the group's own invite link. Reserved names (`admin`, `support`, `help`, `deltachat`, `api`, ... and `RESERVED_USERNAMES`) are for the admin only. New column `verified`; the cards say "Verified invite short link" only for verified claims, web pages and the chat text card say "Not verified" otherwise, and **`GET /api/username/<name>` answers only verified claims** (an unverified one is 404 `not_found`). Existing claims start unverified and become verified by the contact sync within minutes when their link's key is the owner's key (group claims: when the link carries the bot's own key; `admin_<name>` claims at upgrade); the admin can verify any other old claim with the new `/verify <name>`. "Verified" ties a link to its claimant's key; a group or channel name in it, and the profile name the claimant chose, are still their own text. The response fields are unchanged, so Bouncer needs no change.
- **Rate Limits on Commands and Name Squatting (M2)**: every command is now counted per sender (8 a minute) and per chat (20 a minute) in front of all handlers; over the budget the bot stays silent. `/link` changes are limited to 10 an hour per sender and one key can hold 3 group usernames (`GROUP_CLAIMS_PER_KEY`). `/username <text>` no longer echoes text that is not a valid name. The card image of a `/username` reply is rendered and encoded on a worker thread instead of the event thread, the WebP is cached with the PNG (and encoded with `method=4`, about 4x faster), and a full queue (`CARD_QUEUE_LIMIT`) gets the text card.
- **Image Endpoints (M3)**: `og.png`, `og.svg` and `avatar.svg` have their own per-client limit (`IMAGE_RATE_LIMIT_REQUESTS`, 60 a minute), at most `RENDER_CONCURRENCY` (2) renders run at once, the cache is a real LRU keyed by name, base URL, key, address, name, type, claim age and verified flag, a changed claim drops only its own entries (it used to flush everything), and `ETag`/`If-None-Match` answer 304 without a body. The cached card no longer shows whichever host asked first.
- **Ownership Is More Than a Chat Id (M5)**: claims store the owner's key fingerprint, the core account id and the contact id. In a 1:1 chat, taking over, re-linking, unlinking or showing "your" claim needs the owner's key as well as the chat id; a claim belongs to its own account only. A recreated or restored core database, or a second account, no longer hands old claims to whoever gets the same chat id. Claims from before 1.19.0 carry no key and keep working on the chat id until the sync stores it; **restore `username.db` and the accounts directory together**.
- **Web Rate Limit and Scraping (L1)**: an IPv6 client is one bucket per /64; unknown names answered 404 are limited across all clients (`NOT_FOUND_GLOBAL_LIMIT`, 300 a minute, then 429) so a dictionary run cannot harvest names and the addresses in their invite links. Correction to the 1.17 note: the API's `invite_link` does hold the owner's address and relays, like every invite link; it stays because Bouncer opens it.
- **`/stats` in a Group (L2)**: the scan for another bot (one `get_contact` per member) ran on every `/stats` by anyone; it now runs once an hour per chat.
- **Forwarded Headers (L6)**: `X-Forwarded-For`, `X-Real-IP` and `X-Forwarded-Host` are used only when the TCP peer is a trusted proxy (`TRUSTED_PROXIES`, default loopback and private ranges, which includes the Docker bridge gateway), uvicorn no longer rewrites the peer from them, and pages and cards print `BASE_URL` plus the hosts in `ALLOWED_HOSTS`, not whatever Host the request carried. **A second domain (d.gluek.info in the Caddy example) needs `ALLOWED_HOSTS=d.gluek.info` in `.env`**, or its pages print `BASE_URL`.
- **Container (L4)**: runs as uid 10001 with `read_only`, a `/tmp` tmpfs, `cap_drop: ALL`, `no-new-privileges` and a pids limit; the image no longer contains `git`. On the first start the entrypoint (root, three capabilities) hands `./data` and the account directory to that user and sets `./data` to 700, then drops to it. The account directory is mounted at `/home/app/.config/usernamebot` (same host path `./data/usernamebot`); if `accounts.toml` holds absolute `/root/.config/usernamebot/...` paths from an old core, the entrypoint rewrites them once (backup `accounts.toml.root-paths`).
- **Reproducible Builds and Signed Tags (L5)**: `requirements.txt` has exact versions with hashes (from `requirements.in`; `requirements-dev.txt` adds httpx for the tests; the unused `requests` and `httpx` are gone from the image), the base image is pinned by digest, and Dependabot proposes updates. `update.sh` verifies the signature of the release tag with `git verify-tag` when `VERIFY_TAGS=1` is set in `.env.local` (SSH-signed tags: `ALLOWED_SIGNERS=<file>`); it is off by default until the tags are signed.

### Changed
- **Compose Pids Limit**: the pids limit now sits under `deploy.resources.limits` (`pids: 512`) because Docker Compose v5.7 rejects `pids_limit` next to it, and CI validates the compose file (`docker compose config -q`).
- **Hourly Contact Sync (M4, load gate)**: the pass made up to 5 RPC calls per claim (chat type, full chat, contact, encryption info twice) and one database connection per changed claim. Claims now store their owner's contact id; a pass reads the database once, reads contacts in batches of 200 (`get_contacts_by_ids`), calls `get_contact_encryption_info` once per claim whose key or relays are still to be checked (none for group claims, or verified non-personal links), and writes all changes in one transaction. Claims from before 1.19.0 are resolved to their contact once (2 calls each, stored). Per-message sync of a claimed chat runs at most every 5 minutes per chat, with 2 calls instead of 3; the admin address and key and the two base URLs are cached for 30 seconds (`CONFIG_CACHE_TTL`; `set_admin.py` changes apply within that time); a command sender over their own budget no longer uses up the chat's budget; a claim whose chat cannot be resolved (deleted chat) is retried daily, not every pass. Measured on 1,200 generated claims with a counting fake core (`scripts/measure_sync_load.py`): steady-state pass 6,000 RPC calls and 21 ms CPU before, 1,206 calls and 19 ms after; first pass with every link stale 6,001 calls, 1,201 database connections and 459 ms CPU before, 3,607 calls (including the one-time resolution), 2 connections and 28 ms after; 1,000 messages in one claimed chat 3,001 calls and 3,000 connections before, 3 and 3 after. Scale tests (`tests/test_sync_load.py`) fail on v1.18.3.
- **New Settings**: `ALLOWED_HOSTS`, `TRUSTED_PROXIES`, `IMAGE_RATE_LIMIT_REQUESTS`, `NOT_FOUND_GLOBAL_LIMIT`, `RENDER_CONCURRENCY`, `COMMAND_RATE_LIMIT`, `COMMAND_CHAT_RATE_LIMIT`, `COMMAND_RATE_WINDOW`, `LINK_CHANGES_PER_HOUR`, `GROUP_CLAIMS_PER_KEY`, `CARD_QUEUE_LIMIT`, `RESERVED_USERNAMES`, `CONFIG_CACHE_TTL`; all optional, listed in `.env.example` and passed through `docker-compose.yml`.
- **Database**: new columns `verified`, `owner_kind`, `owner_fingerprint`, `owner_account_id`, `owner_contact_id` in `usernames`, added on startup.

## 1.18.3

### Security
- **Pillow 13**: Raised the pin from `pillow>=10.4.0,<11.0.0` to `pillow>=13.0.0,<14.0.0`; 10.4.0 has many published vulnerabilities (pip-audit). Requires Python 3.11 or newer. The bot's image code (QR codes, OpenGraph card PNG/WebP) uses no removed API and renders identical pixels on the same Python.

## 1.18.2

### Changed
- **Old Messages and Attachments Are Deleted**: The bot kept every attachment it ever received in group chats (2.1 GB on production). The core's local auto-delete (`delete_device_after`) is now set to 24 hours, so messages and their files older than that are removed from the bot's local storage. The bot keeps its own state in its own database and never reads old messages.

## 1.18.1

### Fixed
- **Invite Tokens No Longer Pile Up in the Core**: Reading the bot's own key fingerprint asked the core for a new SecureJoin invite link every time, and each link creates a token that is never removed. This ran on every incoming message (contact sync of a claimed chat, admin check) and on every command; the production core database held 12,749 tokens and gained about 416 a day. The own fingerprint is now read once per account and kept for the process lifetime (a failed lookup is not cached). Measured with a fake core and 1,000 messages in a claimed chat: 2,000 invite-link requests before, 1 after.

### Changed
- **Admin Check on Messages**: The check run on every incoming message only exists to save the admin fingerprint after an email-only `/initadmin`; it now runs only while an admin email is set and no fingerprint is stored.

## 1.18.0

### Fixed
- **"Linked" Shows the Claim Date Again**: The card, web pages and social previews showed the time the record last changed as "Linked", so every contact sync (v1.16.0) that rewrote a personal link reset it to the sync time. Claims now keep a separate `linked_at`, set by `/link`; contact sync only moves `updated_at`. Re-linking the same name from the same chat keeps the original date; a new name or a takeover by another chat starts a new one.

### Added
- **"Updated" Date**: When the link changed after it was claimed, the chat card, `/{username}` preview text and the `/{username}/card` page show `🔄 Updated: …` next to `📅 Linked: …`. The PNG/SVG cards show only the claim date.

### Changed
- **Database**: New `linked_at` column in `usernames`, added on startup. Existing claims take it from `updated_at`, so claims synced before this release show their last sync date as the claim date.

## 1.17.0

### Changed
- **Delta Chat Core 2.66.0**: `deltachat-rpc-server` is pinned to 2.66.0 (was 2.65.0). Core 2.66 removes the `configured_addr` config: `get_config("configured_addr")` now fails with "unknown key", and `addr` has been empty since core 2.61. The bot's own address now comes from its self contact (`dc_fingerprint.get_self_addr()`), which the core fills from the primary relay; this also works on older cores.

## 1.16.1

### Security
- **Admin Check No Longer Fooled by a Display Name**: The contact's key fingerprint was found by searching the whole `get_contact_encryption_info()` text for hex strings, including the line with the contact's display name, so a contact named `x<admin fingerprint>x` passed the admin check. The fingerprint is now read only from the lines under each key header, and the bot's own key is recognised by the fingerprint in its invite link instead of by its address. When the keys cannot be told apart the check fails instead of guessing. The code is in `dc_fingerprint.py`, shared verbatim between the bots.

### Changed
- **Ready for the Core 2.66 Fingerprint Format**: Core 2.66 prints `Me:` instead of `Me (address):` and sorts the key blocks by fingerprint, so finding a key block by address stops working. The new parser handles both formats.
- **Invite Link Sync Matches Keys, Not Addresses**: Contact sync picked the contact's key by its address in the encryption info; it now uses the same parser.
- **Core Pinned to 2.65.0**: `deltachat-rpc-server` was `>=2.62.0`, so any image rebuild pulled core 2.66.0, which removes the `configured_addr` option the bot still reads. Core upgrades are now made on purpose, after reading the core changelog.

## 1.16.0

### Added
- **Relay sync (`r=`)**: personal invite links now carry the owner's full relay list. The bot reads it from the contact's key (`get_contact_encryption_info`, "Relays:"), keeps `a=` on the current address when it is still listed (else the first relay) and puts the other relays (up to 5 in all, as the core reads) into `r=`.
- **Hourly contact sync**: relay changes arrive as core keyupdate messages (core 2.60+), which the core trashes without a message event, so the bot now also re-checks every personal link once an hour (new `contact_sync.py`, first run 2 minutes after start). It only reads the core's local data, no network requests.

### Fixed
- **Links are only synced with their own key**: the sync now compares the contact's fingerprint with the link's. A link registered for another profile or another person is no longer rewritten with the sender's address and name.
- **Address sync never worked**: the old code read `contact.addr`, but the RPC contact field is `address`, so only the name was ever updated.
- **`n=` no longer becomes an address**: the name is taken from the name the contact set (`auth_name`), not from `display_name`, which falls back to the address.
- **`r=` kept intact**: rewriting a link whose `r=` lists several relays encoded the separating commas as `%2C`. The core splits `r=` on raw commas, so the result was one invalid address. Each address is now encoded on its own.

## 1.15.1

### Security
- **HTML/SVG escaping on the web pages**: the profile page (`/<name>`), the `/card` page, the 404 page and the `/og.svg` card inserted names, e-mail, the invite link and the requested path into the page without escaping. A group name like `"><script>…` registered with `/link`, or a crafted URL such as `/<img src=x onerror=…>` on the 404 page, ran script on the site's domain. All such values are now HTML-escaped (XML-escaped in the SVG), and the redirect script gets the invite link as a JSON string literal. A name with `&` no longer breaks the SVG/PNG card either.

### Changed
- **"Open in ArcaneChat" opens the app directly**: for ArcaneChat admin-group links, the button on the profile page and on `/card` now uses an `openpgp4fpr:FINGERPRINT#v=3&…&z=…` URI instead of `https://i.delta.chat/#…`, so the installed ArcaneChat app opens the invite without the i.delta.chat page in between (which offers Delta Chat, which can't join these groups). The `/card` QR code keeps the `https` link, which ArcaneChat scans fine.

## 1.15.0

### Added
- **ArcaneChat Admin Groups**: Invite links with the `z=` group-name parameter (ArcaneChat admin groups) are recognised as groups and flagged `arcanechat_only`. The chat card, the `/link` reply, the OpenGraph description and the SVG/PNG cards say "ArcaneChat only"; the web page no longer auto-redirects such links, shows a notice with a link to https://arcanechat.me and an "Open in ArcaneChat" button; `GET /api/username/<name>` has a new additive `arcanechat_only` field (`type` stays `group`).

### Fixed
- ArcaneChat admin-group links were classified as `contact` (shown as the inviter's email). Because of that, `update_invite_link_contact_info` could rewrite their `a=`/`n=` with the sender's address and name; links with `z=` are now never modified.

## 1.14.1

### Changed
- **Download Limit 64 KB**: Photos, videos and files over 64 KB sent to the bot are no longer downloaded automatically (the bot only reads commands), saving traffic and disk space. Plain text and small attachments arrive as before.

## 1.14.0

### Added
- **Automatic Account Creation**: `serve` without a configured account no longer exits with "There are no configured accounts to serve". The bot asks the core (`init_transports`, core 2.62+) to create an account on the fastest chatmail relay of its built-in list; the core adds further relays in the background. If that fails, the error is logged, `serve` exits and the container restart retries. `bot.py init <addr> <password>` and `bot.py init DCACCOUNT:server.tld` still choose the account explicitly.

### Changed
- **The server runs releases, not the tip of `main`.** `update.sh` deploys the newest `vX.Y.Z` tag, so a merge into `main` reaches the server only once it is released; several PRs can go out together. `UPDATE_REF` in `.env.local` pins a release (`UPDATE_REF=v1.13.0` - a rollback; empty again = newest) or follows a branch as before (`UPDATE_REF=main`). A release tag moved on GitHub or Forgejo makes the update fail instead of deploying the changed code. Errors that stopped the script with a message (both remotes unreachable, an unknown `UPDATE_REF`) now also ping the healthcheck's `/fail`, not only failed commands. The script now runs as one function, so the `git reset` that rewrites `update.sh` cannot confuse the running copy.
- **Releases are published by a tag** (new `.github/workflows/release.yml`): pushing `vX.Y.Z` checks that `commands.py` has that version, creates the GitHub release with the version's section of this file as its notes (an existing release is left alone), then sends the ntfy notification and the `bot-updated` dispatch to `hass-addons-deltachat` (now with `"version"` in the payload). Both used to go out on every push to `main` (`username-changelog.yml`, removed), so Home Assistant users got unreleased code.
- **README**: the "Configure Email and Admin" deployment step is optional now; new "Updates" section on `update.sh`, `UPDATE_REF` and releasing.
- Releasing: merge, then `git tag -a vX.Y.Z -m "..." <commit> && git push origin vX.Y.Z`.
- **Upgrading:** tag `v1.14.0` right after merging this. Until then the new `update.sh` would deploy `v1.13.0`, which still has the old script that follows `main` - and the server would switch back and forth on every run.

## 1.13.0

### Added
- **MIT License**: the project is now licensed under MIT (`LICENSE`).
- **Invite Link in the Lookup API**: `GET /api/username/<name>` now also returns `invite_link`, the invite on `i.delta.chat` (the same link `/username` sends as the card caption; mirror domains such as `i.deltachat.id` are turned into `i.delta.chat`). Delta Chat apps open it directly, while the short link `url` goes through the browser first. Like `/username` and the profile page, it contains the address and fingerprint the user published.

## 1.12.0

### Added
- **Lookup API for Bots (`GET /api/username/<name>`)**: JSON with the username, its type (`contact`, `group` or `channel`), display name and short link (`https://deltachat.id/<name>`); 404 `{"error": "not_found"}` for a name nobody claimed. Bouncer Bot uses it for `@mentions` of people who are not in a group. Unlike the profile page it returns no email address or fingerprint. Requests count against the same limit as profile pages (10 per minute per IP, 429 `{"error": "rate_limited"}`). Other bots cannot use `/username` for this: deltabot-cli ignores messages from bots, and the answer would arrive asynchronously.

## 1.11.0

- **`/transports` Shows the Relay Actually Used for Sending**: Since core 2.61 the core sends through the relay that last worked and switches only when it cannot connect, so the main address (`configured_addr`) says nothing about where mail goes out. `/transports` now lists relays in the order the core tries them, with the current sending relay first, shows the core's send queue (waiting messages and retries) and outgoing status, and per relay the incoming status, when the last message arrived, mailbox storage usage (⚠️ from 80%) and when it was added. The sending order and queue are read from the core's account database (read-only); the report is built by the shared `transports_view.py`.
- **Removed Misleading Per-Relay Sent/Received Counters**: They credited every message to `configured_addr` (or, in some places, the wrong address), so the numbers and "last sent" dates were wrong once the core sent through another relay. Counting them also cost extra RPC calls per message. The `transport_stats` table is left in place but no longer updated.

## 1.10.0

### Removed
- **Bot-Side Relay Failover**: Removed the `MSG_FAILED` failover handler and the resilient-send `send_msg` patch. Both switched `configured_addr` and called `resend_messages`, but since Delta Chat core 2.61 the SMTP relay is no longer chosen by `configured_addr`: the core tries the newest relay first and falls back to the next one if a relay is unreachable. The old logic could no longer switch relays and only caused delayed duplicate resends.

### Changed
- **`/setprimary` and `/resilient` Deprecated**: Both commands are disabled and only reply with an explanation of how the core picks relays now. They are removed from `/help` and the README.
- **`/transports` Sending Order**: Relays are listed newest first, in the order the core tries them for sending, instead of marking `configured_addr` as "Used for sending".
- **Core Requirement**: `requirements.txt` now requires `deltachat-rpc-server>=2.62.0`.

## 1.9.0

### Added
- **Target-Specific Commands in Group Chats**: Commands can be addressed to this bot with a suffix (`/help@username`, `/stats@user`, …); commands addressed to another bot (`/help@yt`) are ignored. Un-suffixed `/stats` is ignored in groups with several bots.

### Changed
- **Private `/help` in Groups**: A plain `/help` sent in a group chat is now answered in a private 1:1 chat with the sender instead of the group, so several bots don't flood it with help texts (the reply ends with a note on how to show it in the group). Addressed `/help@username` is still answered in the group.

## 1.8.6

### Fixed
- **`update.sh` Deployed the Wrong Branch**: Branch detection took the first remote branch in alphabetical order, so a leftover PR branch such as `origin/claude/...` sorted before `origin/master` and was deployed instead (and new `master` commits were reported as "Already up to date"). It now follows the checked-out branch, falling back to `main`/`master`.

## 1.8.4

### Security
- **Web Endpoint Rate Limiting**: Added sliding-window per-IP rate limiting to root homepage (`GET /`) and username card view (`GET /{username}/card`) with HTTP 429 `Retry-After: 60` response headers.
- **Dependency Pinning**: Pinned dependencies to secure ranges in `requirements.txt`.

## 1.8.3

### Security & Hardening
- **Private Chat Enforcement**: Enforced `_is_private_chat` on sensitive commands `/initadmin` and `/addtransport`, preventing credentials or admin claiming from leaking inside group chats.
- **Error Sanitization**: Sanitized user-facing error messages in transport administration commands (`/addtransport`, `/rmtransport`, `/setprimary`, `/transports`, `/resilient`), logging detailed diagnostics to server logs while replying with safe generic notices.
- **Resilient Sending Mode**: Added `_setup_resilient_mode(bot)` and `resilient_lock = threading.Lock()` with automatic failover transport resending and temporary primary address fallback restoration under `try...finally`.
- **Automatic Message Failover**: Added `on_msg_failed` handler with exponential backoff resend across configured mail relays.

### Performance & Concurrency
- **SQLite WAL & Concurrency**: Enabled WAL journal mode (`PRAGMA journal_mode = WAL`), `synchronous = NORMAL`, and `busy_timeout = 5000` via `get_connection()`.
- **Resource Cleanup**: Ensured all database connections strictly adhere to `try...finally: conn.close()`, resolving database connection leaks.
- **Buffered Transport Statistics**: Implemented in-memory write buffer (`_transport_stats_buffer` with `_transport_stats_lock`) and periodic background flushing (`flush_transport_stats`), slashing disk I/O under high traffic.
- **Automated Retention Worker**: Added background daemon worker in `on_start` running periodic stats flushing and expired pending claim cleanups (`cleanup_old_records`).
- **Comprehensive Test Suite**: Added `tests/test_database.py` and `tests/test_transport_commands.py` with 100% pass rate.

---

## 1.8.2

### Added
- **Options.json Fallback for Display Name & Status Text**:
  - `configure_bot_profile` now checks `/data/options.json` fallback when `DISPLAY_NAME` or `STATUS_TEXT` are not set in environment variables.

---

## 1.8.1
- Initial Home Assistant Add-on release.
- Registers custom usernames and short invite redirect links (`deltachat.id`).
- Web interface with Home Assistant Ingress integration on port 8084.
