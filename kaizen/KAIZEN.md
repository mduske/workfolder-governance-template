---
title: "Kaizen Register — <PROJECT_NAME>"
area: meta
type: register
status: active
version: "1.0"
created: <YYYY-MM-DD>
updated: <YYYY-MM-DD>
tags:
  - kaizen
  - register
  - process
  - governance
related:
  - "[[AGENTS]]"
  - "[[kaizen/README]]"
  - "[[OPEN_QUESTIONS]]"
  - "[[log_book/README]]"
description: "Live register of observations about the system of work — recurrence, races, drift, instruction gaps, and governance burden — with a non-binding suggestion column and a five-state row lifecycle."
created_by: <AGENT_NAME>
---

# Kaizen Register — <PROJECT_NAME>

Live register of observations about **how this project is worked on**. Governed by
`AGENTS.md` §12; the full convention is
[`README.md`](README.md), rules `KZ1`–`KZ10`.

**This register is about the system of work, not the subject matter.** The test (KZ1): *is
this about the thing we are working on, or about how we are working on it?* Subject-matter
questions belong in `OPEN_QUESTIONS.md` (§3) or a standing decision (§9) — never here.

**A suggestion here carries no force (KZ3).** The Suggestion column is optional, non-binding,
and **may not be cited by any agent as authority for how to work**. Practice changes only when
a change lands in `AGENTS.md`, a folder `README.md`, a standing decision, or a template — at
which point the row moves to `actioned` and names where it landed. An observation with no
suggested remedy is a complete row.

**Raising an item never blocks the work in hand (KZ9).** Record it and carry on. The one
exception is §2 — if the thing you noticed is that you are about to act against an established
position, stop and surface it now.

## Reading and writing this register

| | |
|---|---|
| **Raise one when** | `recurrence` (2nd occurrence), `race`, `drift`, `gap` (1st occurrence), `burden` (2nd occurrence) — KZ2. |
| **Row ceiling** | ~1,200 characters, of which ~300 is the Suggestion cell — KZ4. Analysis goes to its own `kaizen/` document and the row links to it. |
| **Statuses** | `open` · `watching` · `actioned` · `accepted` · `void` — KZ6. `watching` and `accepted` are real dispositions, not backlog. |
| **Subject** | The system, never the agent — KZ5. Provenance lives in the `log_book/` row. |
| **Before you add a row** | Scan for the same observation first; if it is already here, append the occurrence rather than opening a second row — KZ10. |
| **Every raise and status change** | Gets a `kaizen` row in the day's `log_book/` CSV — KZ8. |

Rows are never deleted or renumbered. `Status` and `Ref` are edited in place as an item moves;
the `Observation` cell is not rewritten — a correction is appended to it. Rows move between
`## Open` and `## Closed` as their status changes. Where an item needs its own analysis
document, that document lives in `kaizen/` and any pointer subsection goes under a
`## Pointers to supporting analysis` heading placed between `## Open` and `## Closed` — never
inline in the tables.

## Open

> **EXAMPLE ROWS — delete both before first real use.** They are here to show the shape: a
> `gap` caught on first occurrence with a suggestion attached, and a `burden` held in
> `watching` with no suggestion at all, which is a complete and legitimate row.

| # | Observed | Class | Status | Observation | Suggestion (non-binding) | Ref |
|---|---|---|---|---|---|---|
| K1 | \<YYYY-MM-DD\> | gap | open | *EXAMPLE.* Identifier allocation across the registers is not atomic. Two agents drafting in the same window can each read a register, see the same highest number, and both claim it — a `Q` row, an `SD` number, or a `K` row here. Nothing in §1, §3 or §9 states an allocation protocol; current practice is an unwritten habit of re-reading the register immediately before writing. | Possibly a one-line rule in §3/§9: re-read the register in the same action that writes the new row, and treat a number as claimed only once written. | `AGENTS.md` §3, §9 |
| K2 | \<YYYY-MM-DD\> | burden | watching | *EXAMPLE.* The three length ceilings — §1 `statement` ~300, §3 Q-row ~2,000, §7 Version Tracking 2,000 — were set to make a qualitative rule operative, but nothing states that the measurement behind them is ever repeated. There is no mechanism by which the project would learn that a ceiling has stopped holding. `watching`: no drift observed yet. | None offered. | `AGENTS.md` §1, §3, §7 |

## Closed

> **EXAMPLE ROW — delete before first real use.** It shows a closed item: the `Ref` cell names
> where the fix landed, and the Suggestion cell is empty because the suggestion is now the
> rule.

| # | Observed | Class | Status | Observation | Suggestion (non-binding) | Ref |
|---|---|---|---|---|---|---|
| K3 | \<YYYY-MM-DD\> | race | actioned | *EXAMPLE.* Two agents' sessions interleaved in a `log_book/` CSV: rows were inserted after the writing agent's own previous row rather than at the file's physical end, landing them above rows another agent had written in the interim. The timestamp column still told the truth; the file's physical order no longer did, which is the whole point of an append-only log. | — | **Landed in** `log_book/README.md` (explicit appending procedure) and `AGENTS.md` §1 |

## Version Tracking

| Version | Date | Author | Description |
|---------|------|--------|-------------|
| 1.0 | <YYYY-MM-DD> | <AGENT_NAME> | The Kaizen register: seven-column schema (`#`, `Observed`, `Class`, `Status`, `Observation`, `Suggestion (non-binding)`, `Ref`), the `## Open` / `## Closed` split, and the reading-and-writing summary pointing at rules `KZ1`–`KZ10` in `kaizen/README.md`. Ships with three marked example rows covering a first-occurrence `gap`, a `watching` `burden` with no suggestion, and an `actioned` `race`; all three are to be deleted before first real use. |
