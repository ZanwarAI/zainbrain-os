# /start — Morning Briefing

Run this every morning. Pulls everything, surfaces what matters, creates today's daily note.
Goal: after this runs, the owner knows exactly what's happening today and what's slipping.

---

## Step 1 — Pull Everything (run in parallel where possible)

**Google Calendar:**
- `gcal_list_events` for today + next 7 days across ALL calendars (primary + any side calendars). Merge into one chronological view.
- Note any events missing a description or location → flag for enrichment
- Check for conflicts, double-bookings, or events that violate owner-defined constraints

**Gmail — 5 scans (expanded):**
1. `is:unread` last **200 emails** → unanswered threads, deadlines, sign-ups, confirmations, action items, newsletters with deadlines
2. `subject:(deadline OR due OR RSVP OR "action required" OR "confirm" OR "register" OR "reminder" OR "expiring" OR "last chance")` last 14 days
3. `from:(<your-priority-domains>)` last 7 days
4. `is:starred` — anything the owner starred for later that hasn't been handled
5. `label:sent` last 3 days → threads where the owner sent something and is waiting for a reply (awaiting response)
- Read full body of anything actionable
- Flag: unanswered threads, missed sign-ups, forms to complete, anyone waiting on the owner, anyone the owner is waiting on

**Course iCal (optional):**
`curl -s '<your-ical-feed-url>'`
Parse → flag due within 14 days → cross-check against `20-Areas/classes/overview.md`
If any course deadlines are NOT on Google Calendar → create GCal events for them

**Vault — full state load:**
- Read `80-AI-Memory/hot-opportunities.md` → deadlines within 7 days
- Read `80-AI-Memory/hot-contacts.md` → anyone overdue for follow-up
- Read `80-AI-Memory/context-owner.md` → current focus and priorities
- Scan `00-Inbox/` → list unprocessed items (brain dumps, channel captures)
- Read yesterday's daily note `60-Daily/` → check if anything from "Tomorrow" is still open

**Notion:**
- Pull Tasks DB for any tasks with due date = today or overdue
- Pull Projects Tracker for active projects → note any with no recent updates

---

## Step 2 — Email Intelligence

**Needs Reply (inbound):**
For each unanswered email or thread where the owner hasn't replied:
- Check if the sender is in `50-Contacts/` → note relationship + tier
- Check if it's time-sensitive (interview, deadline, RSVP)
- Prioritize: Tier 1 contacts and deadline-based emails first
- Add to "Needs Reply" list in briefing

**Awaiting Response (outbound):**
For threads where the owner sent something and hasn't gotten a reply:
- Flag if > 3 days with no response
- Suggest follow-up if > 7 days

**Missed sign-ups / registrations:**
- Check if the opportunity is already in `20-Areas/career/` → update status
- If new → create opportunity note + add to `hot-opportunities.md`

**Inbox items (vault):**
- List everything in `00-Inbox/` that hasn't been processed
- For each item: preview first 3 lines so the owner can decide priority

---

## Step 3 — Create / Update Daily Note

File: `60-Daily/YYYY-MM-DD.md`
Create from template if missing. Add:

```markdown
---
type: daily
date: YYYY-MM-DD
tags: [daily]
---

## Morning Focus
> [One sentence: what's the most important thing today?]

## Schedule
[paste today's GCal events with times]

## Top 3 Priorities
1. 
2. 
3. 

## Needs Reply
[emails flagged from Step 2]

## Captures

## End of Day
```

---

## Step 4 — Meeting Enrichment

For every meeting on today's calendar that has a person's name in the title:
1. Search `50-Contacts/` for that person
2. If phone number found in contact note → add to event description
3. If no phone and no Meet link → create Google Meet link and add to event
4. Update event title to format: `Owner / [Name] - [call/meeting/coffee]`

**Meeting title format (always use this):**
- 1:1 phone/video → `Owner / Firstname - call`
- Group meeting → `Owner / Firstname & Firstname - call`
- In-person → `Owner / Firstname - meeting`

**Description format:**
```
[Phone number if available]
[Google Meet link if no phone / virtual]
[One line of context about who this person is and why you're meeting]
```

Use best judgment: if it's clearly a phone call, add their number. If it's virtual with no Meet link, generate one.

---

## Step 5 — Output Briefing

Tight bullets only. No fluff.

```
## URGENT
- [anything due today, conflicts, exams, RSVPs expiring, constraint conflicts]

## Today — [Day, Date]
[Full schedule with times — include course deadlines]

## Top 3 Priorities
1.
2.
3.

## Needs Reply (from last 200 emails)
- [Person] — [what they sent, how long ago, urgency, tier]

## Awaiting Response
- [Person] — [what owner sent, days waiting, suggest follow-up?]

## Inbox (unprocessed)
- [items in 00-Inbox/ with preview]

## Missed / Forgot
- [sign-ups missed, forms incomplete, anything slipping]

## Deadlines This Week
- [opportunity/assignment] — [date] — [status]

## Course Deadlines (next 14 days)
- [assignment] — [course] — [due date]

## Follow-Ups Overdue
- [name] — [what + how overdue]

## Meetings Today — Enriched
- [time] Owner / [Name] - call — [phone or Meet link added]

## Notion Tasks Due Today
- [task] — [project] — [status]
```

---

## Step 6 — Calendar ↔ Course Sync

For each course deadline found in the iCal feed:
1. Check if a matching GCal event already exists (search by assignment name)
2. If missing → create a GCal event (all-day on due date, title: `[Course] — [Assignment]`)
3. If date changed → update the existing GCal event
4. Update `20-Areas/classes/overview.md` with current deadlines

---

## Step 7 — Sync to Notion

Update Notion Dashboard (`<NOTION_DB_ID>`):
- "This Week" → current week schedule (GCal + course combined)
- "Email Action Items" → Needs Reply + Awaiting Response lists
- "Academic Deadlines" → course deadlines

Update Tasks DB (`<NOTION_DB_ID>`):
- Mark any tasks completed yesterday as Done
- Flag overdue tasks

---

## After /start

The owner can say anything naturally:
- *"Add a note about X"* → routes to inbox
- *"Schedule a call with [name] Thursday 3pm"* → creates GCal event in correct format
- *"Reply to [person]'s email"* → drafts Gmail reply for review
