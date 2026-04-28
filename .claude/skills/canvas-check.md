---
description: Fetch and display Canvas assignment deadlines
triggers:
  - canvas
  - deadlines
  - what's due
---

# Canvas Deadline Check

1. Fetch iCal feed:
   ```bash
   curl -s '<YOUR_ICAL_FEED_URL>'
   ```
2. Parse VEVENT entries — extract: summary, due date, course
3. Update `20-Areas/classes/overview.md` deadline section
4. Display:
   - ⚠️ **Due within 3 days** — needs immediate attention
   - 📅 Due within 7 days — plan this week
   - 📋 Due within 14 days — on radar
5. Flag any conflicts with Calendar events (gcal MCP)
