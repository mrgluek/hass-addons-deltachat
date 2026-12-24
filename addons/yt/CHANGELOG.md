# Changelog

## 1.19.4

### Changed
- **Hardening** of resource limits, request checks and network settings.
- Thumbnails and cover art are fetched over the same connection (proxy or direct) as the page they belong to.
- `/ytms` keeps a track that is already in the library and says so; missing lyrics are added, the library scan is asked for again and the next track or part is still offered. A track appears in the library only once it is complete.
- The same short reply ("please wait", usage) is not repeated to a user within a minute.
- Stricter checks for admin commands; `/rmtransport` works in a private chat only, like `/addtransport`.
- A size or duration refusal is answered at once instead of being tried on every download channel.

### Fixed
- Saving a track with a long title in a non-Latin script no longer fails with "File name too long".
- A section of a video on a site that keeps the video ID in the link's query (`watch?v=`, `video?z=`) is cut from the right video.
- Times that do not make a valid range are answered with an error.
- Section, chapter and part commands work for links that end in `#...`.
- Links are recognised as Yandex Music by their host name.

### Load
- No new timer and no new database connection. In a test with 2000 stored links, a shown link costs 2.9 ms CPU (4.1 ms before), 4 database connections (as before) and 2 free-space checks.
- Tests: `tests/test_resource_limits.py`.

## 1.19.3

### Changed
- **Input validation hardening** for video links and IDs. A value that is neither an http(s) link nor a video ID is answered with "That is not a video link or ID.".
- Load: a few string and path checks per download and at most 5 extra DNS lookups per request. No new timer, query or connection.
- Tests: `tests/test_input_validation.py`.

## 1.19.2

### Added
- **Three fixes for the RU proxy route, set per channel** (from the stream-drop study of 2026-12-21: on "cold" videos the first media request through `ru` hangs and yt-dlp gives up after four 15 s timeouts, a full repeat on the same channel passed 5 of 5; the HLS manifest handshake through `ru` hangs for about 10 s on every run; ffmpeg sections through `ru` failed 12 of 12). Each switch takes channel names as in `DOWNLOAD_CONFIG_ORDER` (`ru` and `ru+cookies` are separate channels); unset or empty keeps the defaults, **on for `ru` and `ru+cookies`, off for every other channel**; `none` turns the switch off everywhere:
  - `DOWNLOAD_STREAM_RETRY` (default `ru:1,ru+cookies:1`; `name:count`, count 0-2): after a stream error (read timeout, "Got error", "Giving up", "more expected", connection reset, a stalled stream) the download is repeated on the same channel in a new yt-dlp run (new page data and media URL) before the next channel. Never after an error about the video itself (stopped since 1.19.1), a sign-in demand, 403, a size limit or the 5-minute limit; link info is never repeated. The repeat sits inside the one yt-dlp slot, so it adds no slot use.
  - `DOWNLOAD_SKIP_HLS` (default `ru,ru+cookies`): `--extractor-args youtube:skip=hls` for YouTube links (together with the mobile player client of a retry as one `youtube:` argument).
  - `DOWNLOAD_SECTION_LOCAL` (default `ru,ru+cookies`): a video section is the normal download cut locally with ffmpeg (the old fallback path; audio sections were always local), without running ffmpeg's `--download-sections` first; no attempt row for the skipped run.
- **Statistics rule for the repeat.** The failed first run is stored with the new outcome `retried`, which is neutral like `busy`: left out of a channel's success rate, of the all-channels verdict and of the soft alert; the repeat stores the real outcome (`ok` or the failure class). So one stream error never makes two failure rows, and a flaky stream that the repeat fixes stays visible as `retried` in the channel's top errors. Worst case on a dead route: two runs of up to 5 minutes on that channel.
- Not changed: chunk size 4M, socket timeout 15 s, the PO provider; `direct`, `backup` and `direct+cookies` run as before unless named in a switch.
- Load: at most one more yt-dlp run per failed stream on a channel that has the retry on; no new timer, query or connection per row; `retried` is one more `INSERT` for that run.
- Tests: `tests/test_channel_switches.py` (parsing and defaults, the retry exactly once and only on stream errors, never on video errors, sign-in, 403 or a size limit, the `retried` row and the verdict, `skip=hls` only on the named channels with and without the mobile client, local section on `ru` and the old ffmpeg section on other channels).

## 1.19.1

### Fixed
- **An error about the video itself ends the channel loop at once.** A link whose error is about the video (x.com post with no video: "No video could be found in this tweet"; YouTube "Video unavailable. This video is not available"; also private, removed, members only, copyright, a live stream or premiere not yet available, unsupported link) was tried on every channel in `DOWNLOAD_CONFIG_ORDER` (ru, direct, backup, direct+cookies) and each channel got a failed attempt, so `/stats` showed direct, direct+cookies and backup at 0% and the admin alert "all routes failed" fired for such links. Now the first channel's answer ends the loop in link info, video, audio, section, `/ytms` and `/yts`, and the user gets the reason ("There is no video in this post.", "This video is not available.", "Private video.", ...). The x.com text used to reach the user as the generic "Download failed".
- **Rule for YouTube "unavailable".** The same video can be "unavailable" on one channel and "sign in" on another, so the decision is made on the whole text. Video-level (the loop stops): "Video unavailable" / "This video is not available" / "has been removed" / "account ... terminated", private, members only, copyright, live/premiere, unsupported URL, no video in the post. Channel-level (the loop goes on): anything with "Sign in to confirm you're not a bot" (also when the text says "unavailable" too), "try again later" / rate limits, region blocks ("in your country"), timeouts, stalls, HTTP 403. A bare "Video unavailable. This video is not available" is taken at its word; that is the one residual risk if a proxy ever returns it for a video that another channel could fetch.
- The address-limit text ("Video unavailable ... try again later") used to be turned into the fixed text "This video is not available." before the loops saw it; it is now "YouTube is limiting requests from this address. Try again later." so it stays a channel error.
- The video download no longer retries lower resolutions (three more attempts on the same channel) or rewrites the answer into the 30 MB size-limit text when the error is "not available" about the video.
- **Statistics.** Such attempts are stored with the existing video-level outcomes (`unsupported` for no video in a post, `unavailable`, `private`, ...), which `/stats` already leaves out of a channel's success rate; the other channels now get no attempt at all. They add no `all_failed` row, no "Requests failed on all channels" count and no admin alert. Sign-in demands and timeouts still count as channel failures and the loop goes on to the next channel.
- Load: fewer yt-dlp runs and fewer `INSERT`s for these links (one instead of up to four, and no repeated resolutions); nothing new per row.
- Tests: `tests/test_channel_stats.py` (`VideoErrorStopsFallback`: the x.com and YouTube examples through link info, video, audio, `/ytms` and `/yts` with a fake yt-dlp: one channel asked, outcome stored, no `all_failed`, no alert, reason shown, `/stats` block; sign-in and timeout still go to the next channel; ambiguous texts stay channel errors, also after the user-facing rewording).

## 1.19.0

### Added
- **Statistics per download channel.** Each yt-dlp run (link info, video, audio, section) writes one row to the new `channel_attempts` table (one `INSERT`, index on the time): time, channel as named in `DOWNLOAD_CONFIG_ORDER` (`ru`, `direct`, `backup`, `direct+cookies`, ...), kind, outcome, duration, and the YouTube video id (empty for other sites; no URL, chat, user, proxy or cookie). Outcome classes come from the existing error classification: `ok`, `signin`, `stall`, `timeout`, `forbidden`, `other`, and video-level failures (`private`, `unavailable`, `unsupported`, `live`, `members`, `copyright`, `size`) that are not counted against a channel. A request that failed on every channel adds one more row (`*`, `all_failed`). Rows older than 30 days are removed with one `DELETE` a day.
- **`/stats` for the admin in a private chat** ends with a compact monospace block per window (24 h and 7 days): per channel attempts, success %, median duration of successful attempts, top two failure classes, and the number of requests that failed on all channels. Other users and group chats get `/stats` as before.
- **Admin alerts** (private chat, like the disk warning): when a request fails on all channels (`ALERT_ADMIN_ON_ALL_FAILED`, default `1`), at most one message per `ALERT_INTERVAL_MIN` (default 30 minutes) with the failure count since the previous one and the reasons per channel; and an optional soft alert when a channel's success rate in the last hour is below `ALERT_CHANNEL_SUCCESS_MIN` with at least 5 attempts, once per interval per channel. The soft alert is **off by default** (`0`): it has no memory of "already reported", so a channel that is weak all day would repeat it every interval.
- **Alert rules (from the independent audit).** The verdict "all channels failed" is made from the set of outcomes of the request, not from the last channel's error: if any channel gives a verdict about the video itself (`private`, `unavailable`, `members`, `live`, `copyright`, `unsupported`, `size`) there is no alert; a request with no attempt at all (Yandex without a token, busy bot) has none either. An address limit (YouTube's "try again later") is the class `ratelimit` and a region block ("in your country") is `geo`; both count as channel failures, not as "video unavailable". No alert when the file is sent from the cache (only the caption's info failed) or for sites other than YouTube. The alert slot is spent only when the message was sent (`_notify_admin` reports the real result); a failed send is retried after a minute.
- **Known limits (not changed in this release):** the window of the all-failed message after a long quiet time covers the whole time since the previous message (and a restart resets it to the interval); a burst's tail after the first alert is reported only with the next failure after the interval; `/stats` mixes info and download attempts and counts the mobile-client retry as a second attempt; `_error_class` reads the whole stderr (a retry line can win over the final `ERROR:`); `video_id` is stored but not read; alert timers live in memory, so a restart allows one early alert. Also known: the download loop treats an error text that contains "not available" as a format/size problem, so a YouTube answer "Video unavailable ... try again later" ends the request on the first channel with the size-limit text instead of trying the next channel (the attempt itself is recorded as `ratelimit`); the loop does not stop early on a video verdict either. New settings are in `.env.example`, `docker-compose.yml` and the README.
- Load: one `INSERT` per attempt (and one per fully failed request); reads only for the `/stats` block (2 queries) and the alerts: the all-failed check runs at most once per interval and the success-rate check at most every 5 minutes, after a failed attempt, each as one grouped query over the time index. No query per row or per message.
- Tests: `tests/test_channel_stats.py` (classes incl. `ratelimit`/`geo`, the all-failed verdict by outcome set, the real download loops of `_do_download` (video, audio, section), `_do_ytms` and `_do_yts` with a fake yt-dlp, cache and non-YouTube cases, the real `_notify_admin` path and its failure, classes, rows written by real `_run_ytdlp` runs against fake yt-dlp processes, secrets absent, the alert limits and texts, `/stats` for the admin in a private chat, a group and a non-admin with real deltachat2 types, 10,000 rows with bounded query counts and retention).

## 1.18.1

### Changed
- **A download through a proxy channel gives up on a dead route in about a minute, not 2.5.** The bot set no network options for yt-dlp, so a stalled `googlevideo.com` read through `RU_PROXY` ran on yt-dlp's defaults: a 20 s socket timeout and 10 retries ("read timeout" ten times, about 2.5 minutes), and only then the next channel in `DOWNLOAD_CONFIG_ORDER` / the default order was tried; a connection that keeps trickling bytes never times out and ran until the 5-minute limit. For video and audio downloads that go through `PROXY`, `RU_PROXY`, `YANDEX_PROXY` or `BACKUP_PROXY` (not the direct channel, not link info, not `/yts`) yt-dlp now gets `--socket-timeout 15 --retries 3 --fragment-retries 3 --retry-sleep http:1`, and for YouTube links `--http-chunk-size 4M` (this yt-dlp sets no chunk size for YouTube, so the whole stream was one long request; now a stuck chunk is re-requested alone). Worst case for a dead route is about 63 s.
- **Stall watchdog.** The download directory is watched already (size cap). On these runs it is now also watched for progress: when the data has started and the directory does not grow for 60 s, the yt-dlp process group (with its ffmpeg) is killed and the attempt ends with "⏱ Download stalled (no data for 60 s)", so the next channel starts at once. The time before the first byte (extraction, JavaScript challenges) is not counted. Concurrent fragments are not changed (yt-dlp's default of 1; the YouTube formats seen in testing are plain HTTP, not fragmented).
- If the cause is the proxy (its own link to `googlevideo.com` is slow or cut), the bot cannot repair it; this change only makes it fail over sooner. The direct channel keeps yt-dlp's defaults, so a bot with no proxy configured behaves as before.
- Tests: `tests/test_proxy_download_settings.py` (which runs get the options and which do not, valid yt-dlp values, the watchdog against real child processes: stall after data, growing file, quiet start, old files, and the video/audio result that lets the next channel run).

## 1.18.0

### Added
- **PO tokens for YouTube (`POT_PROVIDER=1`, off by default).** When YouTube answers a server address with "Sign in to confirm you're not a bot", yt-dlp can send a Proof-of-Origin token. The image now carries the `bgutil-ytdlp-pot-provider` plugin (2.0.2, pinned in `requirements.txt`) and its token script (same version, pinned to a commit in the `Dockerfile`, dependencies installed with `deno install --frozen`), run by the Deno that is already in the image. With `POT_PROVIDER=1` in `.env` the bot adds `--extractor-args youtubepot-bgutilscript:server_home=/opt/bgutil/server` to every yt-dlp run, for all channels (direct, `PROXY`, `RU_PROXY`, backup; link info, video, audio, sections, `/yts`). Without it the plugin finds no script and does nothing, so the default behaviour is unchanged.
- **Script mode, not a second container.** The script runs as a child of yt-dlp, with the same stripped environment and the bot's local filtering proxy as its upstream, so its requests keep the public-addresses-only filter and no port is opened; a separate provider container could not reach the filtering proxy (it listens on the bot container's loopback) and would need its own network rules and a compose service that `docker-compose.override.yml` on a host would have to know about. The cost is one Deno start per token: about 5 s the first time after a container start, about 1.5 s with the script's own token cache (`~/.cache/bgutil-ytdlp-pot-provider`, 6 h), well inside the 30 s link-info and 300 s download limits.
- Needs one rebuild (`docker compose up -d --build`); after that `POT_PROVIDER` is a switch that needs only a restart. `docker-compose.override.yml` is not involved; the variable is passed by `docker-compose.yml` like the others.
- Tests: `tests/test_pot_provider.py` (switch values, the argument reaches `_run_ytdlp` for direct and proxy channels next to the filtering proxy and the guarded ffmpeg, retry with mobile clients keeps both extractor arguments, no secrets in the tool environment, plugin/script versions and Deno version stay in step).

## 1.17.2

### Changed
- **Delta Chat Core 2.71.0**: `deltachat-rpc-server` is pinned to 2.71.0 (was 2.66.0). Core 2.71 removes `Contact.is_key_contact`, `Message.show_padlock`, `is_encrypted` and `ChatType.Mailinglist` from the JSON-RPC, drops unencrypted messages and ad-hoc groups, and migrates old address-contact chats on the first start; 1.17.1 already reads the removed fields safely, and the bot uses none of the removed methods. Checked with the real 2.71.0 wheel: unit tests and an rpc-server start with account creation. Moving back to 2.66.0 still opens the migrated database.

## 1.17.1

### Fixed
- **Admin contact lookup works on chatmail core 2.71.** Core 2.71 removes `Contact.is_key_contact` (with `Message.show_padlock`, `is_encrypted`, `ChatType.Mailinglist`); the lookup of the admin's key contact read it with the default "no" and skipped every contact, so it always fell back to the address lookup and the fingerprint saved by `/initadmin` was no longer used to pick the admin's device. A missing `is_key_contact` now counts as "key contact" (core 2.71 lists only key contacts); core 2.66 still sends the field and address-only contacts are still skipped. The bot reads none of the other removed fields. The core pin is unchanged.
- Tests: `tests/test_admin_contact.py` has cases with real `deltachat2` payloads with and without the field.

## 1.17.0

### Added
- **`/cookies` (admin, private chat only): update the YouTube cookies from Delta Chat.** Attach a Netscape `cookies.txt` (browser export, up to 512 KB) to a message in the private chat with the bot and put `/cookies` in the caption. The bot does not replace `data/cookies.txt`; it merges by identity (domain, path, name): every cookie in the upload replaces the stored one or is added, and for each YouTube/Google domain in the upload (`youtube.com`, `google.com` and their subdomains; `.youtube.com` and `youtube.com` count as one) stored cookies of that domain that are not in the upload are removed, so stale session cookies do not stay. Cookies of any other domain (Yandex, Instagram, ...) are not touched. The file must start with the Netscape header and hold at least one valid cookie line, else nothing changes. A 0600 backup `cookies.txt.bak-<time>` is made first (the last 3 are kept), the new file is written through a temporary file and an atomic rename, with mode 600 and the owner of the old file, under the same lock the downloads use. The attachment message is deleted afterwards when possible; the reply gives counts per domain (added, updated, removed, kept) and whether YouTube sees a logged-in session. No cookie value is logged or sent back. Refused for non-admins, in groups and for forwarded messages.
- Tests: `tests/test_cookies_command.py` (merge rules with realistic multi-service cookie files, backups, mode, lock, refusals, handler with real deltachat2 types).

### Changed
- The cookie sanitizer's line cleanup is a function of its own (`_sanitize_cookie_text`); behaviour is unchanged.

## 1.16.2

### Fixed
- **Section links (`/yt_ID_start_end`) failed at the first yt-dlp call.** Sections forced `player_client=android,web` (audio sections `android,ios,web`); without cookies and PO tokens those clients return 403 or "Requested format is not available". The audio base download for sections no longer forces them either. Sections now use yt-dlp's default clients like every other download; the mobile clients stay only as the retry for plain downloads.
- The full download plus local cut fallback now also runs when a section fails with "Requested format is not available" (before: only on ffmpeg exit codes and 403, so this error ended the link). A failed section is not retried with the mobile clients.

### Changed
- A failed yt-dlp download attempt (video and audio) logs the first 300 characters of its stderr (URL credentials masked).

## 1.16.1

### Fixed
- **Section links (`/yt_ID_start_end`, `/ytm_ID_start_end`) through a proxy.** When yt-dlp's ffmpeg is refused on the media URL (`ffmpeg exited with code 251`, 403), the bot falls back to the full download plus a local cut. That fallback forced the mobile player clients (`android,ios,web`), which return no usable formats without cookies or a PO token ("Requested format is not available"), so the fallback failed and the whole link failed. The full download now uses the same player clients as any normal download. A failed section download is also no longer retried with the mobile clients (it is not a player-client problem); a plain 403 or "format not available" on a full download still gets that retry.
- Tests: `tests/test_section_proxy_fallback.py` (fake yt-dlp and ffmpeg runners; fails on 1.16.0).

## 1.16.0

### Added
- **`DOWNLOAD_CONFIG_ORDER`** sets which download configurations (proxy + cookies) the bot tries and in what order. Names: `default`, `direct`, `ru`, `backup`, each with or without `+cookies` (`direct+cookies,ru+cookies`). `direct` is no proxy at all, `ru` is `RU_PROXY` (before this, `RU_PROXY` was only used for Russian services and never as a YouTube attempt). Unknown names are ignored with one warning each, `+cookies` names are skipped without `data/cookies.txt`, proxies that are not set are skipped, and if nothing usable is left (or the value is empty or unset) the built-in order stays: default with cookies, default without, backup without, backup with. Log lines name the attempt ("RU proxy with cookies"), never the proxy address. In `.env.example`, `docker-compose.yml`, README.

### Fixed
- **False "CAPTCHA / verification challenge required" in `/status`.** The check looked for the word captcha anywhere in the youtube.com page, but the normal page's JS config contains it (reCAPTCHA settings), so a working cookie session showed as blocked. A challenge now needs a real sign: a redirect to `consent.youtube.com`, a `/sorry/` or recaptcha URL, HTTP 429, or a small page with a captcha form and no `ytcfg`.
- The same check now goes the way downloads go: through the local filtering proxy and the upstream of the first cookie attempt in the configured order (it used `PROXY` directly before).

## 1.15.1

### Changed
- **yt-dlp 2026.11.23 → 2026.12.12** (newest stable on PyPI; 2026.12.06 is skipped on the way). YouTube fixes in the two releases: reworked player JS handling and `yt-dlp-ejs` 0.9.0, adjusted default player clients, another `web_embedded` fallback, fixed `webpage` and `tv_simply` client extraction, a fixed `player_js_variant` extractor-arg, clear warnings for gated videos, muxed m3u8 formats for livestreams. No Instagram change in either release.
- **Deno stays at 2.9.8**: yt-dlp 2026.12.12 asks for `deno>=2.9.8` (its pinned extra is exactly 2.9.8), so the Dockerfile pin and checksums are unchanged. No breaking change for how the bot calls yt-dlp: `--js-runtimes deno:<path>`, `--extractor-args youtube:player_client=...`, `--no-config`, `--no-cache-dir` all work as before.

### Checked (macOS venv, Python 3.12, Deno 2.9.8, no cookies, no tokens)
- YouTube (`dQw4w9WgXcQ`): info and a 360p download (9.1 MB) work, same as 2026.11.23. With `player_client=android,ios,web` (the bot's retry) only 360p comes back and yt-dlp warns about missing SABR/PO-token formats. This was a home IP; a datacenter IP (de2) is gated more often and may still need cookies or a PO token.
- Instagram reels (`C8mZ5p2Nl5h`, `C-kKKyOvQ3k`, `DEmkqQMNXW1`) and a post: `Instagram sent an empty media response`, identical on 2026.11.23 and 2026.12.12. Instagram refuses these without a logged-in session, so this release does not fix those links. "No video formats found" on Instagram is typically a photo-only post.

## 1.15.0

### Added
- **Download by reaction.** React to a link preview (the message with `📼 480p /yt_ID   💿 Opus /ytm_ID`) with 📼, 🎬 or 📹 for the video, or 💿, 🎵 or 🎧 for the audio. It runs the same path as `/yt_ID` / `/ytm_ID` for the person who reacted: the same size and duration limits, yt-dlp queue, rate limit (1 per minute, admin exempt), allowed-bots list, anti-spam and cache. The button's own range (`/yt_ID_10_70`) is kept. Only previews the bot itself sent count: it remembers each preview's two commands in a new `previews` table (kept 2 days) and a reaction reads them from there, never from the message text (a video title or a sent file's caption could contain `/yt_...` or start like a preview). Reactions on any other message cost no RPC. The save buttons (`/yts`, `/ytms`, admin only, private chat) are not reactions, the bot's own reactions are ignored, and only newly added reactions count (remove and add again to retry). A second reaction on a preview whose download is still running does nothing and does not use up the rate limit. The event handling follows the WebPreview bot (`ReactionsChanged`, reactions read from core, per-contact "seen" set).
- **Settings:** `REACTION_VIDEO_EMOJI` (default `📼,🎬,📹`), `REACTION_AUDIO_EMOJI` (default `💿,🎵,🎧`; an empty value turns a reaction off) and `REACTION_EDIT_PREVIEW` (default `1`). `.env.example`, `docker-compose.yml` and the README have them.
- **Preview edit (switch `REACTION_EDIT_PREVIEW`, default on).** After a reaction-started download, the file is sent as a reply (quote) to the preview, and the preview's text is edited: the used button becomes `✅ 📼 480p (~10.6 MB) sent below ⬇️`, the other buttons (and the admin's save line) stay. With `0` the file is a plain separate message and the preview is not touched. `/yt_ID` and `/ytm_ID` always send a separate message.
- `tests/test_reactions.py` (real `deltachat2` types) and `tests/e2e_reaction_download.py` (real core and a real chatmail relay, two throwaway accounts; run by hand with `YT_E2E_RELAY=<relay>`).

### Audit (Gemini Neon, security + load, before merge)
- Fixed: commands taken from the message text (title/comment injection could start a download of another URL; a sent file whose title starts with `[Video:` counted as a preview and could be edited) → now read from the `previews` table. Blocked contacts are ignored and the event's chat must be the preview's chat. `_seen_reactions` keeps only the trigger emoji, so other reactions cannot evict entries. The duplicate check runs before any RPC. At most 8 reaction downloads run or wait at once (`MAX_REACTION_JOBS`), more get ⏱. `_mark_preview_sent` is serialized, so video and audio finishing together both get marked, and it edits the button line (last matching line).
- Not changed (accepted): a rate-limited or duplicate reaction still uses the user's rate-limit slot like a command does; `REACTION_EDIT_PREVIEW=0` leaves the buttons live like the commands; `⏱` on a shared preview can overwrite the bot's status reaction.

### Limitation found (real relay, core 2.66)
- **The preview cannot become the video.** `send_edit_request` takes only new text. Core refuses an empty text and keeps the original attachment, so the thumbnail stays and a file cannot be added, swapped or removed by an edit. The closest working behaviour is the reply plus the edited preview above; deleting the preview for everyone and sending the file alone would "replace" it but also removes the other buttons, so it is not done.

## 1.14.2

### Changed
- **Save buttons on their own line, only in the admin's private chat.** The link listing used to put the download buttons and the save buttons on one line. Now line 1 is `📼 480p (~10.6 MB) /yt_ID   💿 Opus (~2.5 MB) /ytm_ID` for everyone, and line 2 is `📼 💾 Save to Jellyfin /yts_ID   💿💾 Save to Navidrome /ytms_ID`, shown only when the sender is the admin and the chat is a private 1:1 chat (not in groups, not for others). The same rule and wording apply to the "Save to Navidrome" lines under a sent track or part. `/yts` and `/ytms` themselves are unchanged.

## 1.14.1

Hotfix: the Jellyfin library scan after `/yts` works with Jellyfin 12.

### Fixed
- **"Jellyfin rejected the API key (HTTP 401)" after every save**: Jellyfin 12.4 answers 401 to the `X-Emby-Token` header (and to `?api_key=`) and accepts the key only as `Authorization: MediaBrowser Token="<key>"`. Every Jellyfin API call now builds its request in one helper that sends that header. The key still goes nowhere else: not into the URL, logs or chats. `POST /Library/Refresh` is unchanged (it is the library refresh endpoint of the Jellyfin API and answers 204).
- **`/stats` and `/help` check the key**: the Jellyfin line now calls the authenticated `GET /System/Info` and says "API key rejected" for a wrong key (without a key it still uses `/System/Info/Public`). A rejected key is logged with the header format that was sent, never the key.

## 1.14.0

### Added
- **`/yts` (admin only): save a video into the Jellyfin library.** `/yts <url>`, `/yts_<video_id>`, and a `💾 /yts_<id>` button next to the `/ytms_` buttons in a link's listing. It has its own download path with its own limits (not the 50 MB / 30 min of `/yt`): best video up to 720p plus best audio merged to mp4, at most 2 GB (`--max-filesize`, and a final check), at most 1 hour (`--match-filter`, no live streams), directory watchdog at 2 x 2 GB + 512 MB (the video and audio streams and the merged file exist together) and a 1 h timeout. All limits are settings: `YTS_MAX_HEIGHT`, `YTS_MAX_BYTES`, `YTS_MAX_SECONDS`, `YTS_TIMEOUT_SECONDS`. It uses the same yt-dlp slot (`MAX_CONCURRENT_YTDLP`), proxy, cookie and fallback handling, and the same duplicate-request guard as the other downloads.
- **Layout:** `<JELLYFIN_MEDIA_DIR>/<Channel>/<Year>/<Title> [<id>].mp4` plus `.nfo` (title, plot, aired date, studio = channel, `uniqueid` youtube; values XML-escaped, control characters removed), `-thumb.jpg` and `.en.srt`/`.ru.srt` when yt-dlp got them. Every path part goes through the file-name cleaner and the result is checked to stay inside the Jellyfin folder (also against symlinks). Sidecars are written first and the video last, each under a temporary name and then renamed. Folders are 0755 and files 0644 (Jellyfin runs as another uid). A video with the same id already in the folder is skipped, never overwritten, and the reply says so.
- **Free-space check:** `/yts` refuses to start with less than `YTS_MIN_FREE_GB` (default 10) free on the Jellyfin folder.
- **Jellyfin library scan:** after saving, `POST {JELLYFIN_URL}/Library/Refresh` with the key from `JELLYFIN_API_KEY` in the `X-Emby-Token` header (never logged, never followed through a redirect). If the call fails the file stays saved and the reply says the scan failed. URL and key are optional.
- **`/stats` and `/help` show Jellyfin** (reachable, version, free space of the folder), cached for 5 minutes like the Navidrome line.
- `.env.example`, `docker-compose.yml`, `docker-compose.override.yml.example` and the README got the Jellyfin settings, the `/jellyfin` mount, the bot-uid write permission and the Jellyfin library setup.

### Fixed (audit of this release)
- **`/yts` downloads fit the local proxy's per-connection caps**: the filtering proxy closed any connection after 15 min or 2 GiB, which a slow 1 h / 2 GB download can exceed. `/yts` now goes through a second proxy instance with caps of the download timeout (+60 s) and 2 x `YTS_MAX_BYTES`; chat downloads keep the old caps.
- **No repeated hour-long downloads**: a size, duration, timeout or filter error ends the `/yts` instead of trying the next cookie/proxy configuration; the 403 retry with the mobile client starts in an empty directory (it used to get a fresh watchdog budget on top of the leftovers).
- **One `/yts` at a time**: a second one is answered with "Another /yts is still running" instead of taking more yt-dlp slots, temp space and library space. The duplicate guard is one key per video for the whole bot (any URL form, any chat).
- **Disk**: free space is also checked for the temporary directory before starting, and again (file size included) just before the copy into the library.
- **Duration**: a video without a known duration is refused (it used to slip past the limit); the yt-dlp filter is now strict.
- **Overwrite protection**: the "already in the library" check is repeated in the save step against the metadata of the finished download; `[` `]` are removed from the id in the file name (they broke the duplicate check); channel and title are cut to fit 255 bytes.
- **Cleanup**: unfinished `.yts-*.part` files in the library are removed at startup; if the video cannot be placed, the .nfo/thumbnail/subtitles written for it are removed too. Thumbnail (5 MB), subtitle (2 MB each) and subtitle count (6) are capped. A folder created by a parallel save no longer fails the save; the temporary file is written through its open descriptor.
- `/yts` ignores forwarded messages.

### Load
One yt-dlp + ffmpeg job per `/yts` command, under the existing slot limit; no timer, no per-item loop. The status check is one HTTP request every 5 minutes at most, only when the admin asks for `/stats` or `/help`. Copying the finished file, the Jellyfin call and the free-space check run in worker threads, not on the event loop. The Jellyfin folder is read once per command (one directory listing to see whether the video is already there).

## 1.13.1

Hotfix: the compose file is accepted by Docker Compose v5.7 again.

### Fixed
- **`docker compose` failed on Compose v5.7.0**: 1.13.0 set `pids_limit: 512` on the service while `deploy.resources.limits` was also present, and Compose v5.7 rejects that with `can't set distinct values on 'pids_limit' and 'deploy.resources.limits.pids': invalid compose project`, so `update.sh` could not start the new version. The limit is now `pids: 512` under `deploy.resources.limits`; the value (512) and every other limit are unchanged.

### Added
- **CI check**: the test workflow runs `docker compose -f docker-compose.yml config -q`, so a compose file that Compose cannot parse fails the pull request.

## 1.13.0

Fixes all 15 findings of the 2026-11-30 security and load audit of v1.12.2 (H1-H3, M1-M8, L1-L4).

### Security
- **SSRF closed (H2)**: A user could make the bot fetch an internal address and send the answer back (thumbnail redirects, cover art, and `yt-dlp`'s own later requests). Now every connection the bot itself makes for a user-chosen URL (thumbnails, cover art, Yandex preview, comment lookups) is resolved once, every address checked, and the connection made to the checked address, so redirects and DNS rebinding cannot swap it; a name that does not resolve is refused. `yt-dlp`, its `ffmpeg` and `deno` are pointed at a filtering proxy inside the bot (`netsafe.py`, modelled on the one in deltachat_webpreview 2.33.0) that applies the same rules to every request they make, redirects and media segments included, and chains to the configured `PROXY`/`RU_PROXY`/`YANDEX_PROXY`/`BACKUP_PROXY` (`http://` or `socks5://`). Blocked: private, loopback, link-local, carrier-grade NAT (100.64.0.0/10), Docker and other non-global ranges, IPv4-mapped and NAT64 forms, the privileged ports other than 80 and 443, and whatever is listed in the new `BLOCKED_NETS` setting (put the host's own public IPs there). The proxy serves one request per plain-HTTP connection and marks its answer `Connection: close`, so a client that reuses a connection cannot reach another host through it. `ffmpeg` as started by `yt-dlp` is a wrapper (`ytguard/ffmpeg`) that refuses every network input except `http(s)` (`rtsp://`, `tcp://`, `rtmp://` and the like would open sockets that bypass the proxy), allows only the protocols a proxied fetch needs and only ordinary media containers (HLS, DASH, MP4/MOV, Matroska/WebM, MPEG-TS, FLV, Ogg, MP3, AAC, WAV, FLAC, ...) for network input, so demuxers that open further URLs named in their data (IMF, SDP, concat) cannot be used to reach internal addresses, and takes `file:` inputs only from the download directories. The proxy parses requests strictly (duplicate or odd `Content-Length`, chunked bodies, folded or malformed header lines are refused, `Host` is the validated host), gives the origin 30 s in total to send a response head, and answers 503 instead of 403 when DNS lookups are saturated. The proxy URL is also set in the tool's environment, which no longer contains the bot's tokens and passwords. Thumbnails and cover art must be small images (1 MB / 2 MB, magic bytes checked). With a proxy configured the name is now resolved by the bot, not by the proxy, and the proxy is told the checked IP.
- **TLS verification on (M1)**: `--no-check-certificate` is gone from all `yt-dlp` calls, including those that send login cookies through proxies.
- **Admin by key only (M7)**: without a stored fingerprint nobody is admin (an address can be forged); `/initadmin` refuses a contact whose key is not visible yet; `set_admin.py --email` needs a fingerprint.
- **No internal text in chats (L3)**: users get fixed messages; yt-dlp errors and exceptions stay in the log.
- **Cookies (M6)**: `cookies.txt` is sanitized under a lock, only when it changed, through a unique temporary file; `yt-dlp` gets a per-run copy and never writes the original; refreshed cookies are written back atomically only if the original did not change meanwhile, the result is complete, and only for domains that were already in the file.
- **No process-wide proxy switching (M8)**: the Yandex proxy is given to the Yandex client object; `HTTP_PROXY` in `os.environ` is never touched, so it cannot stick for the whole process.
- **Container (L1)**: the bot runs as uid 10001 (`BOT_UID`) with all capabilities dropped, `no-new-privileges` and `pids_limit: 512`; `.env` is no longer copied into the image; Deno is installed from a pinned release with a SHA-256 check; `yt-dlp` is pinned (`2026.11.23`). **Deploy: the account directory mount moves to `/home/bot/.config/ytbot` and the entrypoint does a one-time `chown` of `./data`; see the README ("Container user and permissions").**

### Fixed
- **Downloads no longer hang after the 6th overlapping one (H1)**: the shared `asyncio.Semaphore` is replaced by `threading.BoundedSemaphore` slots. Before, the 6th waiting download hung forever and every later one failed with "bound to a different event loop" until a restart.
- **Timed-out `yt-dlp` is killed with its children (H3, M3)**: processes run in their own process group and the group is killed on timeout, cancellation and after exit, so `ffmpeg` and `deno` do not survive. Local `ffmpeg` runs have a 300 s timeout and a 4-slot limit, and a timed-out or failed run no longer leaves a partial file that is used as the result.
- **Size caps (M2)**: audio gets `--max-filesize` (150 MB; 300 MB and at most 4 hours for the base track of a section); every download directory is watched and the process group is killed when it passes its cap (200 MB video and sections, 300/450 MB audio), which also covers servers that never announce a size; the 2 GB cache limit is enforced after every download, not hourly. Video sections cannot use `--max-filesize` (it compares the size of the whole video), so they rely on the directory cap and the timeout.
- **Bounded reads (M4)**: the comment scraper fetches only exact YouTube hosts (it used to accept any URL containing the text `youtube.com`), reads at most 4 MB per request with a total deadline, and goes through `PROXY`; the Yandex preview and the service status checks have byte caps too.
- **Comment lookups once per video (M5)**: the tracklist lookup in YouTube comments (up to 7 requests) runs only when link info is shown, once per video; the result, including "nothing found" (but not a failed request), is stored in `info_cache` and reused by downloads and sends.
- **Small state (L4)**: greeted contacts live in their own pruned table (old `greeted_<id>` rows are migrated away), the "already sent" notice map is pruned by age, leftover `/tmp/ytbot_*` and `/tmp/ytms_*` from a crash are removed at start, and the welcome text is posted only where the chat is known to be a 1:1 chat (it used to be posted into groups when the chat object had no `type`).
- A per-video download lock was never released from the registry when a download raised.
- Settings `DISPLAY_NAME`, `STATUS_TEXT`, `SUBSONIC_*`, `MUSIC_DIR` and `DENO_PATH` were read by the code but not passed by `docker-compose.yml`; they are now (a test compares the two lists).

### Changed
- **Link auto-info is rate limited (H3)**: 5 per user and 10 per chat per minute, at most 12 link-preview threads, and the same link shown again in the same chat within 10 minutes goes out without thumbnail. Link-info runs share the 5 `yt-dlp` slots with downloads (`MAX_CONCURRENT_YTDLP`), wait at most 20 s for a slot and stop trying more cookie/proxy configurations after 75 s. A download that finds the bot busy says so instead of retrying every cookie/proxy configuration.
- **`/stats` and `/help` (L2)**: in a group, "is there another bot here" is asked once per hour per chat and looks at no more than 200 members; the admin's YouTube, Yandex and Navidrome checks are cached for 5 minutes and run off the event thread.

### Load: what runs how often (generated workload, `tests/load_measure.py`, fake `yt-dlp`, v1.12.2 -> 1.13.0)

Production size for reference: the bot is in a few dozen chats; link messages arrive per message, `/yt` and `/ytm` at most once per user per minute.

| Workload | v1.12.2 | 1.13.0 |
| --- | --- | --- |
| 1 user, 100 link messages: `yt-dlp` processes / peak at once / thumbnail fetches / comment lookups / replies | 100 / 73 / 100 / 100 / 100 | 5 / 5 / 5 / 5 / 5 |
| 40 users, 100 link messages in one group: `yt-dlp` / thumbnails / replies | 100 / 100 / 100 | 10 / 10 / 10 |
| 100 users in 100 chats, 1 link each: `yt-dlp` / peak at once | 100 / 100 | 12 / 5 |
| 50 users paste the same link in one group: `yt-dlp` / thumbnail fetches | 50 / 50 | 10 / 1 |
| 20 `/stats` in a 300-member group: `get_contact` RPCs | 6,000 | 200 (one scan per hour per group, at most 200 members) |
| 10 admin `/stats`: YouTube + Yandex + Navidrome network checks | 30 | 3 |
| One `yt-dlp` that times out with a child process: time to return / processes left | 30 s / 2 | 1 s (timeout set to 1 s for the test) / 0 |
| 100 link messages: CPU of the bot process | 0.37 s | 0.03 s |
| 256 MB through the filtering proxy (loopback): CPU / wall | - | 0.12 s / 0.08 s (direct read: 0.06 s / 0.04 s) |
| Container: processes and threads with 5 real `yt-dlp` runs (video, audio, section, with `ffmpeg` and `deno`) at once | not measured | peak 59 (`pids_limit` 512) |

Per event now: a link message costs at most one thread, up to 4 `yt-dlp` runs (one per cookie/proxy configuration, 30 s each, only while a slot is free), at most one thumbnail fetch of at most 1 MB, and one comment lookup per video per day; a download costs one `yt-dlp` slot, one directory-size check per second, one cookie-file copy per run, and one cache listing after the file is stored. No database connection, RPC or network call was added inside a loop.

## 1.12.2

### Fixed
- **Own Key Fingerprint Is Read Once**: `dc_fingerprint.get_self_fingerprint()` created a new invite link in the Delta Chat core on every call, and the core never removes the old ones. The admin check calls it, and the admin check runs for every download link (rate limit) and every command, so each message added an invite token to the account database. The bot's own fingerprint cannot change for a running account, so it is now read once per account and kept for the life of the process; a failed read is not cached. No extra work on a timer: this removes per-message work. Measured with a fake RPC through `_is_rate_limited` for 1,000 link messages: invite-link calls 1,000 before, 1 after. New tests in `tests/test_fingerprint_cache.py`.

## 1.12.1

### Changed
- **Current Chrome User-Agent**: The browser User-Agent now says Chrome 158 instead of Chrome 120, which had gone stale.

## 1.12.0

### Changed
- **Delta Chat Core 2.66.0**: `deltachat-rpc-server` is pinned to 2.66.0 (was 2.65.0). Core 2.66 removes the `configured_addr` config: `get_config("configured_addr")` now fails with "unknown key", and `addr` has been empty since core 2.61. The bot's own address now comes from its self contact (`dc_fingerprint.get_self_addr()`), which the core fills from the primary relay; this also works on older cores.

## 1.11.2

### Security
- **Admin Check No Longer Fooled by a Display Name**: The contact's key fingerprint was found by searching the whole `get_contact_encryption_info()` text for hex strings, including the line with the contact's display name, so a contact named `x<admin fingerprint>x` passed the admin check. The fingerprint is now read only from the lines under each key header, and the bot's own key is recognised by the fingerprint in its invite link instead of by its address. When the keys cannot be told apart the check fails instead of guessing. The code is in `dc_fingerprint.py`, shared verbatim between the bots.

### Changed
- **Ready for the Core 2.66 Fingerprint Format**: Core 2.66 prints `Me:` instead of `Me (address):` and sorts the key blocks by fingerprint, so finding a key block by address stops working. The new parser handles both formats.
- **Core Pinned to 2.65.0**: `deltachat-rpc-server` was `>=2.62.0`, so any image rebuild pulled core 2.66.0, which removes the `configured_addr` option the bot still reads. Core upgrades are now made on purpose, after reading the core changelog.

## 1.11.1

### Changed
- **Download Limit 64 KB Instead of 1 Byte**: The intent was to skip attachments, but with a limit of 1 byte the Delta Chat core treats every incoming message, plain text too, as too large and fetches it later one by one instead of in the normal batch, which delayed replies to links and commands. With 64 KB links and commands arrive at once, while videos, photos and files sent to the bot (over 64 KB) are still not downloaded.

## 1.11.0

### Added
- **The bot creates its own account.** `serve` without a configured account (a fresh `docker compose up -d`) no longer exits with "no configured accounts": the bot asks the Delta Chat core (2.62+) to create one, and the core picks the fastest chatmail relay from its built-in list and later adds further relays in the background. The new address is logged. An unconfigured account left over from an earlier attempt is reused; if creation fails, the error is logged and the container restart retries. `bot.py init <addr> <password>` and `bot.py init DCACCOUNT:server.tld` still choose the account explicitly. The README's "Configure email and admin" step is now optional.
- Unit tests run on GitHub Actions for pushes and pull requests to `main` (`.github/workflows/tests.yml`).

### Changed
- **The server runs releases, not the tip of `main`.** `update.sh` deploys the newest `vX.Y.Z` tag, so a merge into `main` reaches the server only once it is released; several PRs can go out together. `UPDATE_REF` in `.env.local` pins a release (`UPDATE_REF=v1.10.1` - a rollback; empty again = newest) or follows a branch as before (`UPDATE_REF=main`). A release tag moved on GitHub or Forgejo makes the update fail instead of deploying the changed code. Errors that stopped the script with a message (both remotes unreachable, an unknown `UPDATE_REF`) now also ping the healthcheck's `/fail`, not only failed commands. The script now runs as one function, so the `git reset` that rewrites `update.sh` cannot confuse the running copy.
- **Releases are published by a tag** (new `.github/workflows/release.yml`): pushing `vX.Y.Z` checks that `bot.py` has that version, creates the GitHub release with the version's section of this file as its notes (an existing release is left alone), then sends the ntfy notification and the `bot-updated` dispatch to `hass-addons-deltachat` (now with `"version"` in the payload). Both used to go out on every push to `main` (`yt-changelog.yml`, removed), so Home Assistant users got unreleased code.
- Releasing: merge, then `git tag -a vX.Y.Z -m "..." <commit> && git push origin vX.Y.Z`.
- **Upgrading:** tag `v1.11.0` right after merging this. Until then the new `update.sh` would deploy `v1.10.1`, which still has the old script that follows `main` - and the server would switch back and forth on every run.

## 1.10.1

- **Fix: Low-Disk Warning to the Admin Was Not Delivered**: The warning went to a chat opened with `create_contact(admin address)`, the address-only contact, which current cores cannot send to (`e2e encryption unavailable`). It now goes to the admin's contact with their key: the one with the fingerprint saved by `/initadmin`, otherwise the most recently seen key contact of the admin address.

## 1.10.0

- **Long Audio in 10-Minute Parts**: Videos without chapters that are longer than 60 minutes no longer show "💿 Too long" for audio. The menu offers `💿 Part 1/N` (`/ytm_ID_0_600`), on the same 10-minute grid as video chunks; each part is stream-copied, so the original quality is kept (~10 MB per part). A tail shorter than a minute is merged into the last part. Each delivered part's caption shows `Part k/N` and links the next part (plus `/ytms` for admins). Audio up to 60 minutes is still sent as one file.
- **`/ytms` Saves Long Recordings Part by Part**: `/ytms_ID` on a long video without chapters now saves part 1 instead of refusing, and the reply links `/ytms` for the next part.
- **Part-Aware Navidrome Naming**: Parts are saved as one album (album = video title, artist = channel) with titles like `Title (Part 03/10)`, track numbers `3/10` and file names `03 - Title.opus`. Before, parts of a video without chapters would all get the same file name and overwrite each other.

## 1.9.1

- **Time Range From the Link Is Kept in the Menu**: For a link with a time range (e.g. `?t=34-41`) on a video shorter than 10 minutes, the menu showed the right duration but offered `/yt_ID` and `/ytm_ID` for the whole video. The video, audio and Navidrome commands now carry the range (`/yt_ID_34_41`), and the header shows it. For longer videos the end time is no longer replaced by "start + 10 minutes"; ranges over 10 minutes are offered as video in 10-minute chunks.

## 1.9.0

- **Fixed Lower-Resolution Retry for Tracks and Chunks**: When a video section (`/yt_ID_start_end`) came out over 50 MB, the bot retried at 240p and 144p, but the format selector always picked YouTube's 360p MP4 (format 18) first, so every retry downloaded the same file and failed with "even at lower resolutions". Format 18 is now only preferred at 360p and above; the 240p/144p retries pick a stream of that height.
- **Long Chapters Offered in Parts for Video**: Chapters longer than 10 minutes are offered as video in equal parts of at most 10 minutes (e.g. a 13:27 track becomes two ~6:44 parts). The link menu shows `Track N part 1/2`, each delivered part names itself in the caption, and `▶️ Next part` / `▶️ Next track` links lead through all parts and tracks. Audio (`/ytm`) still downloads the whole chapter, since Opus is small.
- **Size-Limit Error Offers Halves**: If a video section still exceeds 50 MB at the lowest resolution, the error now links its two halves and the audio of the same section instead of the whole video's audio.

## 1.8.1

- **MIT License**: the project is now licensed under MIT (`LICENSE`).

## 1.8.0

- **`/transports` Shows the Relay Actually Used for Sending**: Since core 2.61 the core sends through the relay that last worked and switches only when it cannot connect, so the main address (`configured_addr`) says nothing about where mail goes out. `/transports` now lists relays in the order the core tries them, with the current sending relay first, shows the core's send queue (waiting messages and retries) and outgoing status, and per relay the incoming status, when the last message arrived, mailbox storage usage (⚠️ from 80%) and when it was added. The sending order and queue are read from the core's account database (read-only); the report is built by the shared `transports_view.py`.
- **Removed Misleading Per-Relay Sent/Received Counters**: They credited every message to `configured_addr` (or, in some places, the wrong address), so the numbers and "last sent" dates were wrong once the core sent through another relay. Counting them also cost extra RPC calls per message. The `transport_stats` table is left in place but no longer updated.

## 1.7.0

### Removed
- **Bot-Side Relay Failover**: Removed the `MSG_FAILED` failover handler and the resilient-send `send_msg` patch. Both switched `configured_addr` and called `resend_messages`, but since Delta Chat core 2.61 the SMTP relay is no longer chosen by `configured_addr`: the core tries the newest relay first and falls back to the next one if a relay is unreachable. The old logic could no longer switch relays and only caused delayed duplicate resends.

### Changed
- **`/setprimary` and `/resilient` Deprecated**: Both commands are disabled and only reply with an explanation of how the core picks relays now. They are removed from `/help` and the README.
- **`/transports` Sending Order**: Relays are listed newest first, in the order the core tries them for sending, instead of marking `configured_addr` as "Used for sending".
- **Core Requirement**: `requirements.txt` now requires `deltachat-rpc-server>=2.62.0`.

## 1.6.61

### Fixed
- **`update.sh` Deployed the Wrong Branch**: Branch detection took the first remote branch in alphabetical order, so a leftover PR branch such as `origin/claude/...` sorted before `origin/master` and was deployed instead (and new `master` commits were reported as "Already up to date"). It now follows the checked-out branch, falling back to `main`/`master`.

## 1.6.60

### Changed
- **Private `/help` in Groups**: A plain `/help` sent in a group chat is now answered in a private 1:1 chat with the sender instead of the group, so several bots don't flood it with help texts (the reply ends with a note on how to show it in the group). Addressed `/help@yt` is still answered in the group. Previously a plain `/help` was answered in the group, or silently ignored when other bots were present.

## 1.6.59

### Security
- **SSRF & DNS Rebinding Hardening**: Added `is_safe_url()` with DNS resolution and private IP checks. Tightened PeerTube URL pattern to require valid domain with TLD. Added URL safety checks in `_handle_link_info`, `_do_download`, and `_download_thumbnail` (with 5MB read limit).
- **Dependency Pinning**: Pinned dependencies to secure ranges in `requirements.txt`.

## 1.6.58

### Fixed
- **Float Duration Formatting & Next Chunk Offer Bug**:
  - Safely handle floating-point durations and time parameters in `_format_duration`, `_format_time_range`, and `_parse_single_time_str`, resolving `ValueError: Unknown format code 'd' for object of type 'float'`.
  - Normalize extracted `duration` from yt-dlp metadata to integer across download and cache handlers.
  - Require range parameters (`start_time` or `end_time`) before offering sequential video chunks in `_send_from_cache`, preventing spurious "Next chunk" buttons and duration formatting crashes on whole non-sliced video downloads (e.g. Twitter/X or other hosts with fractional second durations).

## 1.6.57

### Fixed
- **Cache Cleaner NameError**:
  - Define `CACHE_MAX_SIZE` (with `MAX_CACHE_SIZE` backward compatibility alias) matching references in `_cache_cleaner_loop`, resolving runtime `NameError: name 'CACHE_MAX_SIZE' is not defined`.
  - Extract `_clean_cache_once()` helper for deterministic cache pruning execution and isolated testing.
  - Add dedicated test suite `tests/test_cache.py` covering cache expiration, size limit enforcement, thumbnail cleanup, and database retention integration.

## 1.6.56

### Security
- **Private Chat Enforcement**:
  - Restrict `/addtransport` to 1:1 private chats with the bot to prevent leaking mail passwords and chatmail tokens in group chats.
  - Restrict `/initadmin` to 1:1 private chats to prevent ownership claims in group chats.
- **Error Sanitization**:
  - Mask raw exception messages in user replies for `/transports`, `/addtransport`, `/setprimary`, `/resilient`, and `/rmtransport` to prevent leaking internal error details or paths.

### Fixed
- **Resilient Mode & Message Failover Concurrency**:
  - Wrap initial message dispatch and `configured_addr` lookup under `resilient_lock` to avoid transport misconfiguration during concurrent background resends.
  - Wrap sequential resending in `try...finally` to guarantee restoration of the primary transport address upon errors.
  - Fix message failover restoration running inside `with resilient_lock:`.
  - Protect `_message_failover_attempts` with `_message_failover_lock` and enforce FIFO bounding.

### Performance & Database
- **SQLite WAL & Busy Timeout**:
  - Enabled SQLite WAL mode (`PRAGMA journal_mode = WAL`), `synchronous = NORMAL`, `cache_size = -4000`, and `busy_timeout = 5000` for high concurrency without database lock contention.
  - Added indexes on `url_map(created_at)` and `info_cache(created_at)`.
- **Buffered Transport Statistics**:
  - Implemented thread-safe in-memory buffer `_transport_stats_buffer` with 30-second periodic flush, eliminating synchronous SQLite writes on every message.
- **True FIFO Bounded Message Deduplication & Rate Limiting**:
  - Refactored `_processed_msg_ids` to `collections.OrderedDict` (capped at 1000) for deterministic O(1) FIFO eviction.
  - Added thread-safe `_user_rate_limits_lock` with automated pruning of stale rate limit entries.
- **Automated Record Retention Cleanup**:
  - Added `cleanup_old_records(retention_days=30)` in `database.py` integrated into `_cache_cleaner_loop`.

### Tests
- Added `tests/test_database.py` and `tests/test_transport_commands.py` adhering to `AGENTS.md`.

## 1.6.55

### Added
- **Configurable Display Name & Status Text**:
  - `on_init` now checks `DISPLAY_NAME` and `STATUS_TEXT` environment variables with `/data/options.json` fallback instead of overwriting display name with static strings.

## 1.6.54
- Initial Home Assistant Add-on release.
- Audio and music downloads, track slicing, chunked delivery, and Navidrome integration.
- Automatic direct download for Instagram Reels.
