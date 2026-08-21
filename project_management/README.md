---
title: "project_management/"
area: project_management
type: readme
status: active
version: "1.0"
created: <YYYY-MM-DD>
updated: <YYYY-MM-DD>
tags:
  - project_management
  - index
  - planning
related:
  - "[[AGENTS]]"
  - "[[project_management/decisions/README]]"
description: "How the project is planned, tracked, and decided: plans, status reports, and the SD standing-decision series."
created_by: <AGENT_NAME>
---

# project_management/

**How the project is planned, tracked, and decided.** This folder answers "what are we
doing, where are we, and what did we decide?" — as distinct from `research/` (what is
true) and the domain folders (how the thing works).

## Subfolders

| Folder | Holds | Not this |
|---|---|---|
| `plans/` | Forward-looking: milestone plans, workback schedules, scope definitions, budgets. | Status of work already done. |
| `status/` | Point-in-time snapshots: status reports, milestone reviews, retrospectives. **Dated and never rewritten** — a status report is true as of its date. | Live trackers; those are `OPEN_QUESTIONS.md` and the plans. |
| `decisions/` | Standing decisions — the `SD-<NNN>` series that settles what work must align to. Governed by `AGENTS.md` §9; combined state in `SETTLED.md`. | Open questions, research, working notes. |

Add `milestones/` or `roadmaps/` if the project's shape calls for them, each with its own
README (`AGENTS.md` §4).

## Conventions

- **Status reports are snapshots, not living documents.** Name them by date
  (`YYYY-MM-DD_status.md`). A later report supersedes an earlier one by existing; the
  earlier one is not edited to stay true.
- **Plans are living documents** and carry Version Tracking like any other (`AGENTS.md` §7).
  When a plan changes because of a decision, the plan cites the standing decision that
  changed it.
- Every material change here gets a `log_book/` row (`AGENTS.md` §1), and anything still
  undecided gets a Q-row in `OPEN_QUESTIONS.md` (§3) rather than a "TBD" buried in a plan.

## Version Tracking

| Version | Date | Author | Description |
|---------|------|--------|-------------|
| 1.0 | <YYYY-MM-DD> | <AGENT_NAME> | Purpose and layout of `project_management/`: the plans / status / decisions split, the snapshot-versus-living-document rule, and the pointers into the governing sections of `AGENTS.md`. |
