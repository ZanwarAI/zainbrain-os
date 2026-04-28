# /crons — Recreate All Scheduled Automations

Recreate all 3 scheduled cron triggers. Run this at the start of any new session to ensure they're active.

---

## Cron 1 — Morning Briefing (daily 6:57am ET)

**Schedule:** `57 10 * * *` (6:57am ET = 10:57 UTC)
**Action:** Run `/start` command → send briefing to Telegram
**What it does:**
- GCal pull for today + 7 days
- Gmail 5-scan (200 unread, keywords, domains, starred, sent/awaiting)
- Canvas iCal → sync deadlines to GCal
- Hot opportunities + hot contacts check
- Inbox items preview
- Full enriched briefing → Telegram

---

## Cron 2 — Nightly HEARTBEAT (daily 10:03pm ET)

**Schedule:** `3 2 * * *` (10:03pm ET = 02:03 UTC next day)
**Action:** Quick end-of-day pulse → send to Telegram
**What it does:**
- Pull tomorrow's GCal events
- Check hot-opportunities for anything due tomorrow
- Check hot-contacts for follow-ups due tomorrow
- Gmail quick scan: any urgent unread since morning
- Send tomorrow preview + anything missed today → Telegram

---

## Cron 3 — Weekly Review (Sunday 8:03pm ET)

**Schedule:** `3 0 * * 1` (8:03pm ET Sunday = 00:03 UTC Monday)
**Action:** Run `/weekly-review` command → send summary to Telegram
**What it does:**
- Full 7-day summary from daily notes
- Canvas deadlines for next 14 days
- Networking stats (new contacts, follow-ups, overdue)
- Opportunity pipeline review
- Top 5 priorities for next week
- Notion full sync

---

## How to Create

Use the `schedule` skill to create each trigger with the cron expressions above.
Set the working directory to `~/path/to/your-vault` for all three.

Each trigger should:
1. `cd ~/path/to/your-vault`
2. Run the corresponding command
3. Send output to Telegram (chat_id from allowlist)

After creating all 3, confirm back with schedule names and next run times.
