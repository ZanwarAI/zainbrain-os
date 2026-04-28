# /outreach — Cold Email Pipeline

Process outreach queue: enrich contacts, draft personalized cold emails, create Gmail drafts.
Goal: after this runs, all ready contacts have drafts waiting for the owner's review.

---

## Step 1 — Load Context

Read:
- `70-Bases/outreach.base` → find contacts with `status: ready`
- `80-AI-Memory/hot-contacts.md` → current follow-up state
- `.claude/rules/style-guide.md` → Tier 5 cold outreach rules
- `.claude/rules/identity.md` → warm contacts list (NEVER cold-email)

---

## Step 2 — Filter Ready Contacts

For each contact with `status: ready` in outreach.base:
1. Check `50-Contacts/` — if already known or warm → skip, mark `status: skip-known`
2. Check warm contacts list (see `identity.md`) — if match → skip immediately, NEVER draft
3. If contact passes both checks → proceed to enrichment

---

## Step 3 — Enrich via Apollo (main session only)

For each filtered contact:
1. `apollo_people_match` or `apollo_mixed_people_api_search` to enrich
2. Pull: verified email, title, company, LinkedIn URL, company size, industry
3. **Pause every 50 credits** — report credit usage and ask before continuing
4. Update or create contact note in `50-Contacts/[name].md` with enriched data

---

## Step 4 — Draft Cold Emails

For each enriched contact, draft using Tier 5 rules from style-guide.md:
- **Subject:** specific + curious, not salesy
- **Body:** 3 sentences max. Problem → owner's relevance → ask
- No banned phrases. No "hope this finds you well." No "reaching out because."
- Match the context: lead with whichever piece of the owner's profile is most relevant to the recipient.

Create Gmail draft via Gmail MCP:
- `gmail_create_draft` with subject, body, to address
- **Never send** — drafts only for the owner's review

Save draft content to `00-Inbox/outreach-[name].md` with `type: outreach` frontmatter.

---

## Step 5 — Schedule Follow-Ups

For each drafted email:
1. Create GCal event 7 days out: `Follow up: [Name] @ [Company]`
2. Update contact note in `50-Contacts/[name].md`:
   - Set `next_action: follow-up YYYY-MM-DD`
   - Set `stage: lead`

---

## Step 6 — Update Memory

1. Update `80-AI-Memory/hot-contacts.md` with all newly drafted contacts
2. Update outreach.base entries: `status: ready` → `status: drafted`
3. Git commit with message: `vault: outreach batch YYYY-MM-DD — N drafts created`

---

## Output

Report (short bullets):
- Contacts processed: N
- Drafts created: N
- Skipped (known/warm): N
- Apollo credits used: N (remaining: ~X)
- Next follow-up dates
