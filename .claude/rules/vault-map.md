# Vault Map

One job per folder. No overlap.

| Folder | Job |
|--------|-----|
| `00-Inbox/` | Capture only — brain dumps, iMessage texts, unprocessed notes |
| `10-Projects/` | One .md note per active project, YAML frontmatter |
| `20-Areas/career/` | Opportunity notes, career paths, owner-defined screening, reference |
| `20-Areas/classes/` | Course overview, Canvas deadlines |
| `20-Areas/personal/` | Goals, learning plan, personal practice |
| `30-Resources/raw/` | Articles/papers to read — AI reads, NEVER modifies |
| `30-Resources/wiki/` | AI-compiled wiki — AI writes and maintains |
| `40-Archive/` | Dead projects — never opened in normal operation |
| `50-Contacts/` | One .md note per person, YAML frontmatter feeds crm.base |
| `60-Daily/` | Daily notes — agent writes briefing at start, summary at end |
| `70-Bases/` | .base files ONLY — Obsidian live dashboard views |
| `80-AI-Memory/` | Agent state — MEMORY.md pointer index + topic files |
| `_templates/` | Templater templates |
| `docs/` | Specs and design docs |

## Code Projects (live OUTSIDE the vault)
Project tracking notes live in `10-Projects/` with a `path:` frontmatter
field pointing at the project directory on your machine.
