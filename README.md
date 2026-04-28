# ZainBrain OS

> An executive AI assistant that lives inside an Obsidian vault and runs autonomously via Claude Code.

This is a public, scrubbed scaffold of the personal-AI system the author runs on their own life. It is built around three ideas:

1. **The vault is the source of truth.** Everything the agent knows about the owner — contacts, projects, opportunities, daily notes, weekly priorities — lives as plain Markdown files inside an Obsidian vault.
2. **The harness is configurable instructions, not code.** Slash commands, skills, sub-agent prompts, hooks — all version-controlled Markdown.
3. **The agent runs unattended.** Cloud-side cron triggers run morning briefings, nightly heartbeats, and weekly reviews while the owner sleeps; commits and pushes results back to this repo.

## What it does

The agent ships with seven slash commands:

| Command | Purpose |
|---------|---------|
| `/start` | Morning briefing — pulls calendar, email, vault state, hot opportunities, hot contacts; produces today's daily note. |
| `/sync` | Process the inbox — extract action items, update contacts and opportunities, sync to Notion. |
| `/wrapup` | End-of-day review — update memory, mark tasks done, commit. |
| `/weekly-review` | 7-day summary — networking stats, opportunity pipeline, top priorities for next week. |
| `/outreach` | Cold-outreach pipeline — enrich contacts via Apollo, draft emails via Gmail, schedule follow-ups in Calendar. |
| `/opportunities` | Proactive search — web search, screen, draft outreach. |
| `/crons` | Recreate the scheduled remote-trigger automations. |

## Architecture

```
┌──────────────────────────────────────────────────────────┐
│  Obsidian vault (this repo)                              │
│  ── .claude/         agent harness (commands, skills,    │
│                      rules, settings, hooks)             │
│  ── 10-Projects/     active projects, frontmatter        │
│  ── 50-Contacts/     CRM as Markdown                     │
│  ── 60-Daily/        daily notes                         │
│  ── 70-Bases/        Obsidian Base views                 │
│  ── 80-AI-Memory/    pointer index + topic files         │
└──────────────────────────────────────────────────────────┘
            ▲                                  ▲
            │ Claude Code (local)              │ Cloud agents (cron)
            │  – read/write vault              │  – /start every morning
            │  – run slash commands            │  – heartbeat nightly
            │  – call MCP servers              │  – weekly review Sunday
            ▼                                  ▼
   MCP servers: Gmail · Calendar · Notion · Apollo · Granola · Telegram
```

Every command is just an instructions file (`.claude/commands/<name>.md`) describing the steps and the tools to call. The model decides *how* to execute; the file specifies *what* to do.

## Stack

- **[Claude Code](https://docs.claude.com/en/docs/claude-code)** — the CLI agent
- **Obsidian** — vault structure + Bases for live dashboard views
- **MCP servers** — Gmail, Google Calendar, Notion, Apollo, Granola, Telegram
- **Anthropic API** — Claude Sonnet 4.6 / Opus 4.7 depending on task
- **Cloud crons** — scheduled remote agents (e.g. claude.ai/code) push commits back to this repo

## Quick start

```bash
git clone <this-repo>
cd zainbrain-os
# 1. Fill in .claude/rules/identity.md with your own profile and constraints.
# 2. Fill in .claude/rules/integrations.md with your Notion DB IDs, calendar IDs,
#    iCal feed URL, and primary email.
# 3. Configure the MCP servers you want (Gmail, GCal, Notion, Apollo, etc.)
# 4. Open in Obsidian (optional, for the dashboards).
# 5. From Claude Code, run any slash command.
claude /start
```

## Repo layout

| Path | Contents |
|------|----------|
| `CLAUDE.md` | Top-level agent instructions — read first every session. |
| `.claude/commands/` | Slash command definitions (`/start`, `/sync`, etc.). |
| `.claude/rules/` | Identity, integrations, channels, style, vault map. |
| `.claude/skills/` | Reusable skills the agent loads when triggered. |
| `_templates/` | Obsidian Templater templates for new files. |
| `70-Bases/` | Obsidian Base files — table/card views over the vault. |
| `80-AI-Memory/` | Agent's working memory (pointer index + topic files). |
| `10-Projects/`, `20-Areas/`, `30-Resources/`, `40-Archive/`, `50-Contacts/`, `60-Daily/` | PARA-style vault structure. |

## Why this exists

The author wanted an assistant that could actually do work — not just chat about it. Most "AI assistants" are wrappers around chat. This is a wrapper around an Obsidian vault, with autonomous execution via Claude Code, and it's been compounding daily for months.

The repo is shared so others can fork the harness for their own life. The vault itself is empty by design — fill in your own.

## License

MIT.
