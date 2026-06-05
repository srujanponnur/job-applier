---
name: job-applier
description: Work on Project 2 — a personal, session-persistent agent that applies to jobs at top AI-space companies on the owner's behalf (resume, visa constraints, OPT-from-email, scoped target list). Use when building or running the job-application automation.
---

# Project 2 — Personal Job Applier

**Goal:** reduce the manual toil of applying. An assistant that, using the owner's fixed inputs
(resume, visa/OPT status, role preferences), finds and submits applications to a **scoped target
list** of top AI-space companies, keeping a logged-in browser session so re-login isn't needed.

**Folder:** `02-job-applier/`  ·  **Stack:** Python + **Playwright** (persistent browser context)
+ Claude for reasoning (form-field mapping, role/visa matching, parsing OPT details from email).

> **Posture:** automates *the owner's own* applications only. Respect each site's ToS and rate
> limits; human-in-the-loop confirmation before final submit until trust is established.

## MVP (build this first)

1. **Profile module:** structured `profile.yaml` — resume fields, visa status, work-auth answers,
   EEO defaults, target roles/locations. One source of truth for form-filling.
2. **Persistent session:** Playwright `launch_persistent_context(user_data_dir=...)` so logins
   survive. Manual first-login per company, then reuse.
3. **One company end-to-end** (pick the easiest careers portal first, e.g. a Greenhouse/Lever-based
   one) — search roles → match against profile → fill → **pause for human approval** → submit → log.
4. **Application log** (md + Notion "Applications" DB): company, role, url, date, status.

## Stretch

- Scope the full target set: Amazon, Microsoft, Apple, Meta, Netflix, OpenAI, Anthropic.
- **OPT-from-email:** read an inbox (Gmail API) for OPT/EAD updates, extract dates, feed work-auth answers.
- Daily scheduled run (cron/Task Scheduler) over new postings; dedupe against the log.
- Visa-requirement filter so it skips roles that exclude the owner's status.

## Risks to design around

- Anti-bot / ToS: keep volume human-like, prefer official portals, keep human approval in the loop.
- Credential safety: never store passwords in repo; rely on the persistent browser profile + a vault.
- **Definition of done (MVP):** one real application submitted end-to-end with human approval, logged
  to md + Notion, session reused without re-login on a second run.

## Additions worth building (beyond MVP)

- **"Why this role" rationale:** the agent writes a short justification before each submit — trust, an
  audit trail, and your own communication muscle. Pairs naturally with the human-approval gate.
- **Tailored resume / cover snippet:** match resume bullets to the JD per application (retrieval /
  matching practice). Keep every claim truthful — never fabricate experience.
- **Funnel analytics:** applied → response → interview rates, so you can see what's actually working.
- (Plus the hub-wide cross-cutting practices: eval loop, cost telemetry, tracing, ship-it.)
