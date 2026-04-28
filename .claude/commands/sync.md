# /sync — Midday Sync

Process everything in the inbox, update vault state, sync to Notion.

---

## 1. PROCESS INBOX

Read `00-Inbox/` — process all unprocessed files (brain dumps, channel captures, scratchpad).

1. Extract action items → add to relevant project note in `10-Projects/` or opportunity note in `20-Areas/career/`
2. If people are mentioned → check `50-Contacts/`, update existing or create new contact note
3. If opportunities mentioned → check `20-Areas/career/`, create opportunity note if new
4. Flag anything that conflicts with owner-defined constraints per `20-Areas/career/screening-criteria.md`
5. Mark processed items and archive to `40-Archive/inbox/YYYY-MM-DD/`

## 2. SYNC TO NOTION

- **Tasks DB** (`<NOTION_DB_ID>`):
  - Create Notion tasks for any new action items extracted
  - Update status of existing tasks if changed (completed → "Done")
- **Networking CRM** (`<NOTION_DB_ID>`):
  - Add any new contacts created during processing
  - Update statuses for existing contacts (meetings scheduled, responses received)
- **Projects Tracker** (`<NOTION_DB_ID>`):
  - Update progress for any projects worked on today
- **Dashboard** (`<NOTION_DB_ID>`):
  - Refresh "Email Action Items" if new actionable emails found

## 3. UPDATE DAILY NOTE

Append to today's `60-Daily/YYYY-MM-DD.md`:
- Under `## Shipped`: any tasks completed
- Under `## Notes`: key context from inbox processing

## 4. COMMIT

Git add + commit with message describing what was synced.

Report: what was extracted, what was updated, what was archived.
