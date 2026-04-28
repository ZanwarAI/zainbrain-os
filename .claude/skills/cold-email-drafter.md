---
description: Draft personalized cold outreach emails
triggers:
  - cold email
  - outreach
  - draft email to
  - reach out to
---

# Cold Email Drafter

When triggered with a target person/company:

1. **Check 50-Contacts/** — if they're in WARM list, STOP and say so
2. **Apollo MCP enrich** — get title, company, email (main session only)
3. **Web search** — recent activity, publications, talks, news (3+ searches)
4. **Draft email**:
   - Warm, direct, specific — not generic
   - Under 150 words
   - Mention a specific connection point (mutual contact, shared interest, recent work)
   - Clear ask (coffee chat, 15-min call, specific question)
   - No hard sell, no buzzwords
5. **Save** to `00-Inbox/[lastname]-[company].md` (with `type: outreach` frontmatter)
6. **Create Gmail draft** (gmail MCP)
7. **Add to 50-Contacts/[lastname].md** with status: `outreach-sent`, date, and follow-up date (+7 days)
8. **Add Calendar event** for follow-up (gcal MCP)

Template structure:
```
Subject: [specific, not generic]

Hi [First],

[1 sentence: why I'm reaching out — specific to them]

[1-2 sentences: who I am, relevant credibility]

[1 sentence: the ask]

Best,
the owner
```
