<div align="center">

# ☀️ Brief Lite

**The free, self-hostable morning brief. No app needed — just an AI agent and a Mac.**

Two AI cron jobs that read your iMessages, triage them into reminders, and hand you
one tight morning briefing — weather, your day, news, sports, and bets — before you're
out of bed.

</div>

---

Brief Lite is the open-source version of the system behind **[Brief](https://justbriefme.app)**.
It's just **Claude with good prompts** + your Mac's local tools, run on a schedule by
[OpenClaw](https://github.com/openclaw/openclaw). No servers, no scripts to maintain —
the entire logic lives in two prompts.

It runs two jobs:

| Job | When | What it does |
|---|---|---|
| 🌙 **Nightly iMessage triage** | 11 PM | Scans recent iMessages, extracts appointments/tasks/follow-ups, adds them to Apple Reminders (deduped), and pings you what it added. |
| 🌅 **Morning brief** | 5 AM | Weather + today's reminders + last-24h news + your teams' scores + 3 betting picks — delivered to Telegram. |

It's the exact system its author has run every day for months. This repo is the
cleaned-up, parameterized version so you can run it too.

## Want this without the setup?

Brief Lite needs a Mac that stays on, OpenClaw, a Telegram bot, and some tinkering.

**[Brief](https://justbriefme.app)** is the same idea, productized: a native Mac + iPhone
app. It does the iMessage scanning and the morning brief for you, with an in-app review
queue instead of Telegram, on-device AI for privacy, and a one-tap setup. Bring your own
AI key for the premium live-web brief, or use the free tier.

→ **[Get Brief →](https://justbriefme.app)**

## Quick start

1. A Mac with **Full Disk Access** granted to OpenClaw (to read `~/Library/Messages/chat.db`).
2. A **Telegram bot** + your chat ID (for delivery).
3. [`remindctl`](https://github.com/keith/reminders-cli) or any Reminders CLI on `PATH`.
4. Drop the two prompts in [`prompts/`](prompts/) into OpenClaw's scheduler — see
   **[SETUP.md](SETUP.md)** for the cron entries and the exact config.

That's it. No Python, no shell scripts, no crontab. The scheduler fires an isolated agent
turn; the agent does everything and delivers the result.

## What's in here

```
brief-lite/
├── README.md                         ← you are here
├── SETUP.md                          ← step-by-step OpenClaw setup
├── prompts/
│   ├── nightly-imessage-triage.md    ← the 11 PM job prompt
│   └── morning-brief.md              ← the 5 AM job prompt
└── LICENSE                           ← MIT
```

## License

MIT — see [LICENSE](LICENSE). Use it, fork it, make it yours.

---

<div align="center">
<sub>Brief Lite is maintained by the team behind <a href="https://justbriefme.app">Brief</a>.</sub>
</div>
