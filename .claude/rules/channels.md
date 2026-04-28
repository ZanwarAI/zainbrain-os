# Channels

## iMessage / Telegram (Primary)
- Commands: `/start`, `/sync`, `/wrapup`, `/outreach`, `/weekly-review`
- Brain dumps: text anything → agent routes to `00-Inbox/` → confirms back on the same channel
- Proactive alerts: HEARTBEAT results, deadline warnings, outreach summaries
- Format: short, bullet points, no long paragraphs
- Always confirm what was done on the same channel after any command

## Notion Dashboard (Remote agent output)
- Cron triggers (Morning Briefing, HEARTBEAT, Weekly Review) run remotely
- Output lands in the Notion Dashboard configured in `.claude/rules/integrations.md` (`<NOTION_DB_ID>`)
- Vault changes are committed and pushed to your repo
- Pull latest before local sessions: `cd <path/to/your/vault> && git pull`

## Mobile Capture
- Texts to self → land in `00-Inbox/<channel>-TIMESTAMP.md`
- Processed on next `/sync`

## /sync Processing Rules
1. Process everything in `00-Inbox/` (brain dumps, mobile captures, scratchpad)
2. Extract action items → add to relevant project or opportunity note in `10-Projects/` or `20-Areas/career/`
3. People mentioned → check `50-Contacts/`, update or create contact note
4. Career leads → check `20-Areas/career/`, create opportunity note if new
5. Constraint concerns → flag per `identity.md`
6. Archive processed items to `40-Archive/inbox/YYYY-MM-DD/`
7. Sync changes to Notion (Tasks DB, CRM, Projects Tracker)
