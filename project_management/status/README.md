---
title: "project_management/status/"
area: project_management
type: readme
status: active
version: "1.0"
created: <YYYY-MM-DD>
updated: <YYYY-MM-DD>
tags:
  - project_management
  - status
  - index
related:
  - "[[AGENTS]]"
  - "[[project_management/README]]"
description: "Dated point-in-time snapshots — status reports, milestone reviews, retrospectives — true as of their date and never rewritten."
created_by: <AGENT_NAME>
---

# project_management/status/

**Point-in-time snapshots.** Where the project actually was on a given date.

## What goes here

Status reports, milestone reviews, retrospectives. Named `YYYY-MM-DD_<kind>.md`.

## The one rule that matters

**A status report is true as of its date and is never rewritten.** A later report
supersedes an earlier one by existing. Editing an old report to keep it accurate destroys
the only thing it is for — knowing what was believed, and when.

This is the same discipline as `log_book/` (`AGENTS.md` §1) and Version Tracking (§7):
corrections are new records, not edits.

Consequences worth stating plainly:

- Set `status: decided` on a report once published; it is a record, not a living document.
- A report may quote a plan or a decision that has since changed. That is correct and
  expected. Do not "fix" it.
- A report citing `AGENTS.md §N` keeps citing §N even if the section is later renumbered —
  which is why `AGENTS.md` sections are appended, never inserted.

## What a report says

At minimum: what shipped since the last report, what slipped and why, what is blocked and
on which open question, what changed in the plan, and what the next period's commitment is.
Conservative estimation applies (`AGENTS.md` §5) — a status report that reads better than
reality is worse than useless.

## Version Tracking

| Version | Date | Author | Description |
|---------|------|--------|-------------|
| 1.0 | <YYYY-MM-DD> | <AGENT_NAME> | Purpose and conventions for `project_management/status/`: dated point-in-time snapshots that are true as of their date and never rewritten, with the three consequences that follow from that rule. |
