# Delta Chat ↔ Telegram Bridge Bot (`deltachat_telegram_bridge`)

`deltachat_telegram_bridge` acts as a bridge between Delta Chat groups and Telegram groups/channels. It relays messages sent in mapped Telegram groups to corresponding Delta Chat groups, and vice-versa.

## Key Features

- 🔄 **Bidirectional Group Bridging**: Sync messages between Telegram groups and Delta Chat groups.
- 🗑️ **Bidirectional Deletion Sync**: Sync message deletions between both platforms with built-in safety guards.
- ✏️ **Bidirectional Edit Handling**: In-place edit synchronization in both directions.
- 📢 **Public Telegram Channels**: Bridge any public channel to a Delta Chat broadcast group.
- ✨ **Rich Text & Formatting**: Full conversion of Telegram rich text (bold, italic, underline, strikethrough, spoiler, inline code, code blocks, blockquotes, expandable blockquotes, and links) into native Delta Chat Markdown.
- ⭐ **Telegram Paid Media & Extended Types**: Full support for Telegram Paid Media (posts/photos/videos locked with Telegram Stars), Stories, Giveaways, Polls, Contacts, and Invoices without skipping posts.
- 🖼️ **Channel Name & Avatar Sync**: When a bridged Telegram channel changes its title or photo, the Delta Chat chat is renamed and gets the new avatar.
- 📜 **Historical Context**: Pre-fills newly bridged channels with the last 3 historical posts.
- 👤 **Userbot Mode**: Bridge channels without needing administrator permissions.
- 🛡️ **Watchdog & Auto-Reconnection**: Detects and recovers from connection hangs and polling timeouts automatically.
- 📈 **Send Load Statistics (`/status`)**: Shows what is waiting to be sent, the core's unsent backlog, the busiest chats and hourly send statistics (kept 30 days) for capacity planning. Sends stay within the relay's rate limit.
- 🧹 **Automatic Cleanup Worker**: Purges orphaned records and dead ghost groups.

## Configuration

In the **Configuration** tab:

1. **Account Credentials**:
   - `auto_server` *(default: on)*: Select the closest server automatically. **Optional** - if you leave `chatmail_qr`, `email` and `password` empty, the Delta Chat core probes its built-in list of Chatmail servers and configures the closest one that answers, then adds more relays in the background (core 2.61+).
   - `chatmail_qr`: *Optional.* Paste a Chatmail QR string (`DCACCOUNT:...`) or URI to use a specific server instead.
   - Or `email` and `password`: Standard IMAP/SMTP credentials.
   - Only used on first start; an already created account is kept.
2. **Telegram Bot Token**:
   - `telegram_token`: Telegram Bot API token obtained from [@BotFather](https://t.me/BotFather).
3. **Admin & Identity**:
   - `admin_email`: Your Delta Chat email address to gain owner privileges.
   - `admin_fingerprint`: Optional cryptographic OpenPGP fingerprint.
   - `display_name`: Display name shown in Delta Chat profile.
   - `status_text`: Bot status/bio shown in Delta Chat profile.

## Animated Stickers

The add-on converts stickers in a separate process that is confined with Landlock and seccomp, because the files come from strangers. **Home Assistant OS does not enable Landlock in its kernel**, so there animated (`.tgs`) and video (`.webm`) stickers are not converted: the bot logs `Animated stickers are switched off` and sends them as they are.
On a Home Assistant Supervised install the host kernel decides; Debian kernels have Landlock enabled.

## How to Bridge Chats

1. Start the add-on and scan the **ASCII QR code** in the logs.
2. Add your Telegram bot to a Telegram group and make it an admin. Note the Telegram group ID.
3. Add the Delta Chat bot to your Delta Chat group.
4. In the Delta Chat group, send `/bridge <telegram_group_id>` to link them together!
