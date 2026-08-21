---
title: "operations/"
area: operations
type: readme
status: active
version: "1.0"
created: <YYYY-MM-DD>
updated: <YYYY-MM-DD>
tags:
  - operations
  - runbook
  - index
related:
  - "[[AGENTS]]"
description: "Runbooks and recurring procedures for the live, running thing — steps to execute on a cadence or trigger, as distinct from reference material to consult."
created_by: <AGENT_NAME>
---

# operations/

**How the live thing is run.** Procedures that are *executed* — on a schedule, or in
response to a trigger — as distinct from reference material that is *consulted*.

Delete this folder if the project has nothing running.

## What goes here

- **Runbooks** (`type: runbook`): step-by-step procedures with a named trigger, a named
  owner, and an explicit "you are done when…". Monthly close, backup verification, incident
  response, onboarding a new client, publishing cadence.
- **Drills**: the rehearsal of a runbook, and the record of how it went.
- **Checklists** tied to a recurring event.

## What does NOT go here

- **Standards and references** — those are `type: reference`, and live with their subject.
  The test: do you *do* it, or do you *look it up*?
- **One-off project tasks** — those are plans (`project_management/plans/`).
- **Incident history** — the record of what happened goes in `log_book/` and, if it changed
  a decision, in a standing decision. The runbook says what to do, not what happened.

## Conventions

- Every runbook names its **trigger**, its **owner**, its **expected duration**, and its
  **done condition**. A runbook without a done condition is a description, not a procedure.
- Runbooks are written so someone who has never run them can. Name the exact commands,
  paths, contacts, and thresholds; do not assume the reader knows why a step exists — say
  why in a line under it.
- When a drill or a real run finds the runbook wrong, **fix the runbook in that session**
  and bump its version (`AGENTS.md` §6, §7). A known-wrong runbook is worse than none.

## Version Tracking

| Version | Date | Author | Description |
|---------|------|--------|-------------|
| 1.0 | <YYYY-MM-DD> | <AGENT_NAME> | Purpose and conventions for `operations/`: the execute-versus-consult boundary that defines a runbook, what belongs here and what does not, and the trigger / owner / duration / done-condition rules. |
