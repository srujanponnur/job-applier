# Personal Job Applier — project context

> Personal conventions (persona, Claude **auth strategy**, language/stack prefs) live in your global
> `~/.claude/CLAUDE.md` and load automatically — including: **Claude Agent SDK on the Max subscription**,
> **don't set `ANTHROPIC_API_KEY`**. This file is this repo's own context. Run the `/job-applier` skill
> to work on it.

**Goal:** a session-persistent agent that applies to jobs at a scoped list of top AI-space companies on
the owner's behalf — respecting resume, visa constraints, and the OPT date parsed from email.
**Stack:** Python + **Playwright** (browser automation) + Claude Agent SDK (reasoning).
**MCP:** `notion` (application log). Browser automation is Playwright, not an MCP.
**Saves to:** `applications/YYYY-MM-DD-<company>.md` + a Notion "Applications" database.

## Posture (important)

Automates the **owner's own** applications only, behind a human-approval gate. Respect each site's ToS
and rate limits. Never fabricate experience or credentials.

## Cross-cutting practices (build in after the MVP)

- **Eval / feedback loop**, **cost & usage telemetry**, **observability/tracing** (Langfuse/OTel),
  **ship-it milestone** (containerize → schedule → host). Project-specific ones live in the skill.

## Env

`NOTION_TOKEN` (MCP) · `RESUME_PATH`, `BROWSER_PROFILE_DIR` (project-local) — see `.env.example`.
