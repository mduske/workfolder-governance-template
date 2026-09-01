---
title: "project_management/decisions/"
area: project_management
type: readme
status: active
version: "1.1"
created: <YYYY-MM-DD>
updated: <YYYY-MM-DD>
tags:
  - project_management
  - decisions
  - index
  - conventions
related:
  - "[[AGENTS]]"
  - "[[SETTLED]]"
  - "[[OPEN_QUESTIONS]]"
  - "[[project_management/README]]"
  - "[[SD-000]]"
  - "[[project_management/decisions/_SD_template]]"
description: "Index and conventions for the SD standing-decision series — the records that settle what current work must align to."
created_by: <AGENT_NAME>
---

# project_management/decisions/

## Purpose

**The project's standing decisions.** Each record settles something and, by doing so,
removes options from the table. Together they define what current work must align to.

This folder holds the records. **The combined current state lives in
[`SETTLED.md`](../../SETTLED.md) at the project root** — that is what an agent reads before
proposing anything (`AGENTS.md` §9.1). This folder is where the reasoning lives.

Governed by [`SD-000`](SD-000_standing-decisions-convention.md).

## What goes here

A **standing decision** — `SD-<NNN>_<short-slug>.md` — when the decision means work now has
to align to something. One numbered series, with a `class` in front matter:

| Class | Covers | Example |
|---|---|---|
| `substance` | What the thing is: scope, design, vendor, data, capability. | "Vendor B is the selected provider; no parallel fallback is maintained." |
| `policy` | Rules binding conduct — the project's, its users', or its operators'. | "No user-generated content is published without a human review pass." |
| `delivery` | Sequencing, prioritization, scope cuts, deferrals. | "Workstream C is deferred out of milestone 1; it is not re-planned until 3 closes." |
| `process` | How the project itself is run. | `SD-000` itself. |

**One series, not two.** A delivery decision narrows the option space exactly as a
substantive one does, and the boundary is arguable in enough real cases to generate
friction with no payoff. `class` preserves the distinction for filtering.

**The test is not "was this important?" but "does work now have to align to this?"** If
nothing downstream has to change or stay within bounds, it is a `log_book/` row.

## What does NOT go here

- **Open questions** — `OPEN_QUESTIONS.md` at the root, per `AGENTS.md` §3. A record may be
  accepted while carrying unresolved items, but those are Q-rows pointing at the record —
  **never** an open-questions table inside it (SD-000 G7).
- **The combined settled state** — `SETTLED.md`. This folder is records; that is the index.
- **Research and analysis** — `research/`; the record points at it. A record that has grown
  a literature review has overrun.
- **Day-to-day working notes** — `log_book/`.

## Conventions

- **Start from [`_SD_template.md`](_SD_template.md).** It carries the front matter block,
  the metadata table, the section skeleton — including the three sections that make a record
  a constraint rather than a note: **What this rules out**, **Register reconciliation**, and
  **What must now change** — and a closing checklist. Delete the checklist before committing.
- **A record is drafted as a proposal and takes effect only on acceptance** (SD-000 G10).
  Drafting produces the file (status `draft` / Proposed in both places), its index row, a
  `log_book/` row, and Q-rows for open items marked proposed — nothing else: no `SETTLED.md`
  rows, no register sweep, no downstream edits. Acceptance is the decision owner's act, and
  the five-item checklist below runs in that session.
- **File naming:** `SD-<NNN>_<short-slug>.md`. Files prefixed `_` are templates, not
  records, and are not indexed. **IDs are stable and never reused** — including the `D<n>`
  constraint numbers inside a record, which are cited from `SETTLED.md` and from other
  documents. Do not renumber when a decision is reversed; write a superseding record.
- **Every record carries `aliases: [SD-NNN]`** so `[[SD-004]]` resolves without the slug.
- **Records are append-only in substance.** Permitted edits are typo fixes, broken links,
  status/supersession metadata, and appended later findings — each a Version Tracking row,
  not a rewrite (SD-000 G4, G9).
- **A record may accrue `## Later findings` after ratification** (SD-000 G9): dated,
  append-only entries recording something discovered *after* acceptance whose only sensible
  home is the record — a caveat found in use, a constraint that bit differently, an answer
  to a question that keeps being re-asked. **A finding never restates, qualifies, narrows or
  extends a `D`;** if it would, that is a new standing decision. The section is omitted
  until there is one and never carried empty.
- **Cross-link aggressively:** the record links to the plan, status, or research it affects,
  and vice versa. A record with no `related` is a smell.
- **A decision is not the same as a closed question.** If the register asks "which vendor?"
  and the record settles "vendor B", both are recorded: the question is closed in
  `OPEN_QUESTIONS.md` with a link here, and the constraint is added to `SETTLED.md`.
- Front matter per `AGENTS.md` §6 with `type: decision-record` and a `class`; a
  `## Version Tracking` section per §7; a `decision` row in the day's `log_book/` CSV per §1.

## Accepting a record — the checklist

A standing decision is not accepted until all five are done, **in the same session**:

1. **`SETTLED.md`** — constraint rows added to "Active constraints"; closed-off options
   added to "Ruled out".
2. **Register reconciled** — every `OPEN_QUESTIONS.md` row the decision answers, moots,
   narrows, raises, or **supersedes** is dispositioned (`AGENTS.md` §9.4). Both tables:
   `Open` *and* `Closed`. **Blocking**, not deferred.
3. **`log_book/`** — a `decision` row naming the file.
4. **This index** — a row below.
5. **The superseded record, if any** — `Status: Superseded`, **Superseded by** filled,
   front matter `status: superseded`, and its constraints moved to the superseded table in
   `SETTLED.md`.

## Index

| ID | Title | Class | Status | Date |
|---|---|---|---|---|
| [SD-000](SD-000_standing-decisions-convention.md) | Standing decisions convention | process | Accepted | <YYYY-MM-DD> |
| [SD-001](SD-001_EXAMPLE_vendor-selection.md) | *(example — delete on adoption)* Vendor selection for \<capability\> | substance | Accepted | 2026-07-15 |

Template: [`_SD_template.md`](_SD_template.md).

## Version Tracking

| Version | Date | Author | Description |
|---------|------|--------|-------------|
| 1.0 | <YYYY-MM-DD> | <AGENT_NAME> | Index and conventions for the `SD` standing-decision series: what belongs here, the four decision classes, the naming and stable-ID rules, and the five-item checklist for accepting a record. |
| 1.1 | <YYYY-MM-DD> | <AGENT_NAME> | Added the draft-by-default convention bullet (SD-000 G10): a record is drafted as a proposal and takes effect only on the decision owner's acceptance — drafting produces the file, index row, log row and proposed-flagged Q-rows, while the ledger, sweep and downstream edits run at acceptance. The five-item acceptance checklist is unchanged and now runs at acceptance only. |
