# /wrapup — End of Day

Review the day, update vault state, sync to Notion, commit.

---

## 1. REVIEW DAY

- Read `80-AI-Memory/MEMORY.md` → load current state
- Check Notion Tasks DB (`<NOTION_DB_ID>`) for today's tasks
- Identify what was completed today
- Identify what carries forward to tomorrow

## 2. UPDATE VAULT FILES

- **`80-AI-Memory/MEMORY.md`:** Update pointers if any new topic files were created
- **`80-AI-Memory/context-owner.md`:** Update if focus or priorities shifted today
- **`80-AI-Memory/hot-opportunities.md`:** Update if any deadline changed status
- **`80-AI-Memory/hot-contacts.md`:** Update if any contact was mentioned or follow-up completed

## 3. UPDATE DAILY NOTE

Update today's `60-Daily/YYYY-MM-DD.md`:
- `## Shipped` — completed items with details
- `## Blocked` — anything stuck and why
- `## Tomorrow` — top 3 priorities for tomorrow

If the daily note doesn't exist, create it from `_templates/daily-note.md`.

## 4. SYNC TO NOTION

- **Tasks DB** (`<NOTION_DB_ID>`):
  - Mark completed tasks as "Done"
  - Create any new tasks identified during review
- **Dashboard** (`<NOTION_DB_ID>`):
  - Quick refresh of "This Week" if schedule changed
- **Projects Tracker** (`<NOTION_DB_ID>`):
  - Update progress % for projects worked on today
- **Networking CRM** (`<NOTION_DB_ID>`):
  - Sync any contact frontmatter changes

## 5. COMMIT & PUSH

Git add all changes + commit with `vault: wrapup YYYY-MM-DD` + push.

Output: brief summary of the day (3-5 bullets max).
