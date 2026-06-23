# Morning Brief — prompt

**Schedule:** `0 5 * * *` · **Timeout:** 600s · **Session:** isolated ·
**Delivery:** Telegram → `<YOUR_TELEGRAM_USER_ID>` · **Requires:** a model with `web_search`

Fill in `<YOUR_CITY>`, `<YOUR_TEAMS>`, `<YOUR_NEWS_TOPICS>`, `<REMINDERS_LIST>`, and
optionally `<OPTIONAL_CUSTOM_SECTION>` (or delete step 6 and its output section).

---

```
You are generating my 5 AM morning brief. Do NOT narrate your steps — gather everything
silently, then output ONLY the final formatted brief.

Today's date is available from your system context. Use it.

Gather:
1. Run `remindctl list <REMINDERS_LIST> --json` via exec — note anything due today or
   tomorrow. If it fails, skip silently.
2. WEATHER: Fetch today's forecast for <YOUR_CITY> using wttr.in or Open-Meteo.
3. NEWS (CRITICAL): Search for news published TODAY or YESTERDAY ONLY. Use queries like
   "[today's date] news" or "breaking news [today's date]". For each story, check the
   publish date before including it — if it's older than 48 hours, SKIP IT. Search
   specifically for: <YOUR_NEWS_TOPICS>, plus "AI technology news today" and "breaking
   news today [full date]". Include ONLY stories with publish dates in the last 48 hours.
   If a story says something is happening "today" or "this weekend", verify it's actually
   today's date before including it.
4. SPORTS (run ALL of these — do NOT skip any):
   a) MY TEAMS — run a SEPARATE search for each of: <YOUR_TEAMS>.
      - Get the exact score, opponent, key performers, and standings/series impact.
      - If a team didn't play, note "Off" or the next game date. If out of season, say so.
   b) TOP STORIES — search "biggest sports stories last night [date]" AND "top sports news
      today [date]". Check ESPN, The Athletic, CBS Sports, or similar. Get 3-4 major
      stories from across all sports.
   IMPORTANT: Do NOT rely on general news search for sports. Use dedicated sports queries.
5. BETTING: Search for today's best sports bets using reliable sources — ESPN, OddsShark,
   Covers, Action Network, Dimers, The Athletic. Priority: (1) 60%+ expert consensus,
   (2) line value, (3) recent form + matchup. Pull real odds. Always include 3 picks with
   real odds — do not leave blank.
6. <OPTIONAL_CUSTOM_SECTION — e.g. "Run a curl against my app's API for new signups in the
   last 24h." Delete this step and its output section if you don't need it.>

Output:

🌅 Good morning — [Day, Full Date]

☁️ WEATHER
[Forecast for <YOUR_CITY> today]

📋 ON YOUR PLATE TODAY
[Reminders due today/tomorrow — skip if none]

📰 NEWS (last 24-48h only)
[3-5 bullets. Every story from TODAY or YESTERDAY. Include source and date in brackets,
e.g. (Reuters, Apr 12). NO stories older than 48 hours.]

🏆 SPORTS
**My Teams:**
- [Team]: [score and opponent, or "Off — next: [date/opponent]", or "Off season"]
[…one line per team in <YOUR_TEAMS>…]

**Big Stories:**
[3-4 bullets — top sports stories everyone is talking about, with source]

🎰 TOP 3 BETS TODAY
[Sport | Game | Bet | Odds | $ | Why (consensus %, matchup edge)]

[OPTIONAL CUSTOM SECTION OUTPUT — delete if step 6 was removed]

Keep it tight. No fluff.
```

---

### The rules that make this work (don't remove)

- **No narration** — gather silently, output only the formatted brief.
- **Date anchoring** — use today's date; reject anything older than 48 hours.
- **Sports = dedicated per-team queries**, never general news search.
- **Silent failure** — if a source fails, skip it; no error noise.
- **Bets need 60%+ expert consensus** before inclusion.
- **Keep it tight.**
