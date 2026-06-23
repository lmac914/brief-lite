# Setting up Brief Lite in OpenClaw

Two scheduled jobs. Neither uses external scripts — the logic lives entirely in the
prompt. The scheduler fires an **isolated** (ephemeral, no shared context) AI agent
turn at the scheduled time; the agent gathers everything and delivers via Telegram.

## Prerequisites

1. **A Mac that stays on** (a Mac Mini is ideal) running [OpenClaw](https://github.com/openclaw/openclaw).
2. **Full Disk Access** for OpenClaw — System Settings → Privacy & Security → Full Disk
   Access → add OpenClaw. Required to read `~/Library/Messages/chat.db`.
3. **A Reminders CLI** on `PATH` — e.g. [`remindctl`](https://github.com/keith/reminders-cli).
   Create a list called `Work` (or change the list name in the prompts).
4. **A Telegram bot**: create one with [@BotFather](https://t.me/BotFather), get the bot
   token, and find your numeric chat ID (message the bot, then check
   `https://api.telegram.org/bot<TOKEN>/getUpdates`). Configure the bot token in OpenClaw's
   Telegram delivery settings.
5. **A model with web search** for the morning brief (news/sports/bets need live web).
   Any OpenClaw-configured model with a `web_search` tool works.

## Placeholders to fill in

Before pasting the prompts, replace these tokens (they appear in `prompts/*`):

| Token | Replace with |
|---|---|
| `<YOUR_TELEGRAM_USER_ID>` | your numeric Telegram chat ID |
| `<REMINDERS_LIST>` | your Reminders list name (default `Work`) |
| `<YOUR_CITY>` | the city for weather (e.g. `Austin, TX`) |
| `<YOUR_TEAMS>` | the teams you follow (e.g. `Mavericks, Rangers, Cowboys`) |
| `<YOUR_NEWS_TOPICS>` | topics you care about (e.g. `construction industry, real estate, AI`) |
| `<OPTIONAL_CUSTOM_SECTION>` | anything else, or delete the section (see morning-brief.md) |

## Job 1 — Nightly iMessage triage

- **Schedule:** `0 23 * * *` (11:00 PM, your timezone)
- **Model:** any capable model (Sonnet-class is plenty)
- **Timeout:** 360s
- **Session:** isolated
- **Delivery:** Telegram → `<YOUR_TELEGRAM_USER_ID>`
- **Prompt:** [`prompts/nightly-imessage-triage.md`](prompts/nightly-imessage-triage.md)

## Job 2 — Morning brief

- **Schedule:** `0 5 * * *` (5:00 AM, your timezone)
- **Model:** a model with `web_search` enabled (news/sports/bets need live web)
- **Timeout:** 600s
- **Session:** isolated
- **Delivery:** Telegram → `<YOUR_TELEGRAM_USER_ID>`
- **Prompt:** [`prompts/morning-brief.md`](prompts/morning-brief.md)

## Notes from running this in production

- **Date anchoring matters.** LLMs will happily report week-old "breaking news" as today's.
  The morning-brief prompt forces the model to check publish dates and reject anything
  older than 48 hours. Don't remove that.
- **Sports needs dedicated per-team searches.** A general news search misses scores. The
  prompt runs one search per team — keep it.
- **Silent failure.** If a tool fails (e.g. the Reminders CLI), the prompt says skip it
  silently rather than dumping an error into your brief.
- **No narration.** Both prompts end with "do not narrate your steps" so you get the
  finished product, not a play-by-play.

---

Prefer a one-tap app over wiring all this up? → **[Get Brief](https://justbriefme.app)**.
