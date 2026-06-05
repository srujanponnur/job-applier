# Personal Job Applier

A session-persistent agent that applies to jobs at a scoped set of top AI-space companies on the owner's
behalf — using the resume, visa constraints, and OPT date — behind a human-approval gate. Built to cut
the tedium of repetitive applications, not to spam.
A self-directed learning project, built as a clean, standalone portfolio repo.

**Status:** Planned. Scope & MVP live in the `/job-applier` skill.

## Stack

Python + Playwright + Claude Agent SDK · Notion (via MCP).

## Setup

- **Auth:** Claude Max subscription via the Claude Agent SDK — no API key needed (see hub README).
- **Env:** copy `.env.example` → `.env`. MCP config in `.mcp.json`.
- A persistent browser profile keeps you logged into target sites between runs.

> Operates only on the owner's own applications, with approval, respecting site ToS and rate limits.
