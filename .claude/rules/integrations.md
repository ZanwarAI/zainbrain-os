# Integrations

## Tool Priority Rules
- **Scheduling / calendar / meetings → ALWAYS use GCal MCP** (never parse from Gmail)
- **Email drafts → Gmail MCP** (drafts only, never send)
- **Contact enrichment → Apollo MCP** (main session only)
- **Notion → one-way sync only** (vault is source of truth)
- When in doubt: GCal for anything time-related, Gmail for anything message-related

## Google Calendar (GCal MCP) — PRIMARY for all scheduling
- **Always use GCal MCP** for: creating events, updating events, checking schedule, finding free time, adding Meet links
- Never use Gmail to create or modify meetings — always GCal
- On /start: `gcal_list_events` for today + next 7 days from ALL calendars (not just primary). Add every calendar you use as a separate entry below — the agent should merge them all into one chronological view, never rely on primary alone:
  - Primary: `<YOUR_PRIMARY_EMAIL>`
  - <Calendar label>: `<CALENDAR_ID>`
  - <Calendar label>: `<CALENDAR_ID>`
  - <Calendar label>: `<CALENDAR_ID>`
- On HEARTBEAT: pull tomorrow's events → channel summary
- Finding free time: `gcal_find_my_free_time` before suggesting meeting slots
- Course / school iCal feed (optional): `<YOUR_ICAL_FEED_URL>`
  Fetch weekly → parse VEVENT deadlines → update `20-Areas/classes/overview.md`

## Gmail (Gmail MCP) — drafts only
- **Create drafts only** — never send without the owner's review
- Used by `/outreach` and HEARTBEAT for cold email queue
- For reading email: scan last 100 unread on `/start`
- Never use Gmail for anything calendar-related — use GCal

## Notion (Notion MCP — vault is source of truth, one-way sync)
- On /wrapup: sync project frontmatter → Projects DB
- On /wrapup: sync contact frontmatter → CRM DB
- IDs (replace each placeholder with the database ID from your own Notion workspace):
  - Dashboard: `<NOTION_DB_ID>`
  - Career Pipeline: `<NOTION_DB_ID>`
  - Academic Command Center: `<NOTION_DB_ID>`
  - Networking CRM DB: `<NOTION_DB_ID>`
  - Projects Tracker DB: `<NOTION_DB_ID>`
  - Tasks DB: `<NOTION_DB_ID>`

## Apollo (Apollo MCP)
- **Main session only** — never callable from subagents
- Track lead credit balance against your plan — pause every 50 enriches to confirm budget
- On `/outreach`: check `70-Bases/outreach.base` for `status: ready` → enrich → draft via Gmail

## Obsidian Bases
- All `.base` files live in `70-Bases/`
- Syntax reference: `.claude/obsidian-skills/`
