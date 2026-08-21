---
title: "project_management/plans/"
area: project_management
type: readme
status: active
version: "1.0"
created: <YYYY-MM-DD>
updated: <YYYY-MM-DD>
tags:
  - project_management
  - planning
  - index
related:
  - "[[AGENTS]]"
  - "[[project_management/README]]"
description: "Forward-looking plans: milestones, scope definitions, workback schedules, and budgets — living documents that cite the decisions that shaped them."
created_by: <AGENT_NAME>
---

# project_management/plans/

**Forward-looking.** What we intend to do, by when, at what cost.

## What goes here

Milestone plans, scope definitions, workback schedules, budgets, resourcing. One plan per
document; name it for what it plans (`first_milestone.md`, `launch_workback.md`).

## Conventions

- **Plans are living documents.** They carry front matter and Version Tracking
  (`AGENTS.md` §6, §7) and are revised in place as reality moves.
- **A plan cites the decisions that shaped it.** When a standing decision changes a plan,
  the plan names it (`SD-<NNN> D<n>`). A scope cut that appears in a plan with no decision record behind it
  is untraceable six weeks later.
- **No "TBD" in a plan.** An undecided item is a Q-row in `OPEN_QUESTIONS.md` (`AGENTS.md`
  §3) that the plan links to. TBDs in plans are how open questions get lost.
- **Estimates are conservative** (`AGENTS.md` §5): ranges with stated assumptions, downside
  cases surfaced, and every estimate that depends on an open question flagged with the
  question's number.

## Version Tracking

| Version | Date | Author | Description |
|---------|------|--------|-------------|
| 1.0 | <YYYY-MM-DD> | <AGENT_NAME> | Purpose and conventions for `project_management/plans/`: forward-looking plans as living documents that cite the standing decisions shaping them, carry no TBDs, and estimate conservatively. |
