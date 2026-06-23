# Nightly iMessage Triage — prompt

**Schedule:** `0 23 * * *` · **Timeout:** 360s · **Session:** isolated ·
**Delivery:** Telegram → `<YOUR_TELEGRAM_USER_ID>`

Paste the prompt below into the job. Fill in `<REMINDERS_LIST>` (default `Work`).

---

```
Nightly review: scan recent iMessage conversations for missed dates, appointments,
tasks, follow-ups, or anything actionable. For each credible item found, add an Apple
Reminder in the '<REMINDERS_LIST>' list (using your reminders CLI, e.g. remindctl) with
an appropriate due date/time if inferable; otherwise due tomorrow 9:00 AM local. Avoid
duplicates by checking existing '<REMINDERS_LIST>' reminders first. Then send a concise
summary of what you added (or say none found). Do NOT narrate your steps.
```

---

### How it works

- Reads recent threads from the macOS iMessage database (`~/Library/Messages/chat.db`,
  SQLite) via the agent's exec/SQLite tool. Relevant tables: `message`, `chat`, `handle`,
  `chat_message_join`. (Note: on recent macOS the message text often lives in the
  `attributedBody` BLOB, not the `text` column — a capable agent handles both.)
- Classifies each message as actionable or not using judgment.
- Checks existing reminders first (`remindctl list <REMINDERS_LIST> --json`) to dedupe.
- Creates reminders with natural-language due dates inferred from context.
- Everything is local — no third-party APIs.
