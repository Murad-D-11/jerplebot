# JerpleBot

A Discord bot for a high school server. It keeps count of how often each member has joined and left, and announces when someone leaves.

**[Portfolio write-up](https://dashdamirovmurad.com/projects.html#jerple_bot)** on my website.

## Commands

| Command | What it does | Who can use it |
|---|---|---|
| `/leaves` | Shows a member's join and leave counts. Also accepts a user ID, for people who have already left | Everyone |
| `/setchannel` | Chooses where leave announcements are posted | Manage Server |
| `/backfill` | Counts past joins from the server's welcome messages | Manage Server |
| `/ping` | Reports the bot's latency | Everyone |
| `/hello` | Says hello | Everyone |

## Setup

You need Python 3.10 or newer and a bot application from the [Discord Developer Portal](https://discord.com/developers/applications).

1. In the portal, open **Bot → Privileged Gateway Intents** and enable **Server Members Intent**.
2. Install the dependencies:
   ```bash
   pip install discord.py python-dotenv
   ```
3. Create a `.env` file next to `bot.py`:
   ```
   DISCORD_TOKEN=your-bot-token
   ```
4. Run the bot:
   ```bash
   python bot.py
   ```

Keep the token private: `.env` should never be committed.

## How it works

- **Counters, not history.** Each member has one row in a local SQLite database (`members.db`), updated as joins and leaves happen, so a lookup never rereads chat.
- **Resumable backfill.** `/backfill` reads welcome messages oldest first and saves its place every 1,000 messages, so an interrupted scan continues where it stopped.
- **No double counting.** Scanned messages are remembered by ID, and a join already seen live (same member, within 2 minutes) is skipped.
- **Long scans.** A Discord reply token expires after 15 minutes, so the bot falls back to an ordinary channel message.

Old leave times are not recorded anywhere, so past leaves are inferred: every join except a current member's latest one ended in a leave.
