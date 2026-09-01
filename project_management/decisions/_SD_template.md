---
title: "SD-NNN — <mirror the document's # H1>"
aliases:                 # REQUIRED — this is what makes [[SD-NNN]] resolve
  - SD-NNN
area: project_management
type: decision-record
status: draft            # ALWAYS draft while Proposed; decided once Accepted; superseded when
                         # replaced. A new record is created as `draft` and flips only on the
                         # decision owner's acceptance (SD-000 G10).
class: substance         # substance | policy | delivery | process
version: "1.0"
created: YYYY-MM-DD      # unquoted
updated: YYYY-MM-DD      # unquoted
tags:
  - decisions
  # add the subject-matter tags
related:
  - "[[SD-000]]"
  - "[[SETTLED]]"
  - "[[OPEN_QUESTIONS]]"
description: "<one sentence (≤ ~200 chars): what is settled and what it rules out. Pure description — never history.>"
created_by: <AGENT_NAME>   # a name from the roster in front_matter/README.md
# cssclasses:              # add `superseded` if a later decision replaces this one
#   - superseded
---

# SD-NNN — <Title>

| | |
|---|---|
| **Status** | Proposed — not yet binding (SD-000 G10) |
| **Class** | substance |
| **Date** | YYYY-MM-DD (drafting date — advance to the acceptance date on ratification) |
| **Decision owner** | <OWNER_NAME> |
| **Applies to** | <scope> |
| **Supersedes** | <SD-NNN, or the prior position and where it lives, or —> |
| **Superseded by** | — |
| **Governed by** | [SD-000](SD-000_standing-decisions-convention.md) |
| **Open items** | <Q## in `OPEN_QUESTIONS.md`, or —> |

> Not binding while Proposed. On acceptance: binding per SD-000 G3/G4, changed or revoked
> only by a subsequent standing decision naming this one.

---

## 1. Context

What forces a decision, and what stays ambiguous — or keeps getting re-litigated — if none
is made. Name the constraints that matter and link the research that produced them; the
analysis lives in `research/`, not here.

Where a prior position exists, say what it was and why it is being revisited. That framing
is what makes the supersession legible later.

## 2. Decisions

Number each `D1`, `D2`, … — these are the constraint IDs cited from `SETTLED.md`, the
register, specs, and later decisions, so they are permanent.

Write them as **constraints, in the imperative**: something work must align to, not a
description of a conclusion. "Vendor B is the selected provider" — not "we discussed
vendors and preferred B."

### D1 — <short imperative statement>

What is settled, stated so someone can act on it and so a conflicting proposal is
recognisably conflicting. Where a choice was deliberate and might look wrong to a future
reader, say why it was made that way.

### D2 — <short imperative statement>

…

## 3. What this rules out

**The narrowing, made legible.** Required — a decision that rules nothing out has not
narrowed anything, and is probably a `log_book/` row rather than a standing decision
(SD-000 G2).

| Ruled out | By | Reopening requires |
|---|---|---|
| <the option now off the table> | D1 | <a superseding decision / a named event, e.g. "the Q05 drill passing"> |

Copy these rows into the "Ruled out" table in `SETTLED.md`.

## 4. What this supersedes

Required whenever this displaces an existing position. One row per affected document —
this is the follow-through record that makes a supersession auditable in the window between
deciding and rewriting.

| Document | Current state | Required change |
|---|---|---|
| `path/to/doc.md` §N | What it says today. | What it must say. |

State plainly that these documents are **not** edited by this record, and name any review
gate they must pass through (e.g. an outside-counsel or finance review) so nobody
front-runs it.

Delete this section only if the decision displaces nothing.

## 5. Register reconciliation

**Blocking — completed in the same session this is accepted** (SD-000 G6). Every
`OPEN_QUESTIONS.md` row this decision touches, from **both** the Open and Closed tables,
and what became of it.

| Q# | Disposition | Note |
|---|---|---|
| Q0N | answered | Settled by D1. |
| Q0N | **moot** | D2 closed off the fork; the question is no longer askable. Not answered — nobody decided it. |
| Q0N | narrowed | Residual question rewritten in the register; `Constrained by` now names D1. |
| Q0N | **superseded** | Was closed as `answered` on \<date\>; D1 reverses it. Marked in place, supersession note prepended, `Ref` now names this record. |
| Q0N | raised | New question created by D3, pointing here. |

**Did you check the Closed table?** That is the half that gets skipped. If this decision
reverses anything the project previously settled, there is a closed row asserting the old
position right now.

If this table is empty, check again. A decision that narrows the option space almost always
touches the register; an empty table usually means the sweep was skipped, not that there
was nothing to sweep.

## 6. What must now change

What this forces on the work — documents, process, deliverables, permissions, budget,
sequencing. Name owners and dates rather than leaving them implied. Anything still
outstanding here is why the constraint is marked `drifting` in `SETTLED.md`.

| What | Change | Owner | Status |
|---|---|---|---|
| <document or workstream> | <what must move> | <who> | pending / done |

## 7. Consequences

**Positive**

- What this buys.

**Negative / accepted trade-offs**

- What this costs, and what is knowingly accepted. Be honest here — in a year this is the
  section that decides whether the document is trusted.

## 8. Later findings

Optional, and **omitted until there is one** — do not carry it empty. Number it to follow
whatever sections this record actually kept, not necessarily `8`; it is simply the last
numbered section before Version Tracking.

Dated, append-only entries recording a fact discovered *after* this record was accepted,
whose only sensible home is the record itself (SD-000 G9).

> **YYYY-MM-DD —** What was found, and what it means for a reader of this record.

**A finding records what was discovered. It never restates, qualifies, narrows, or extends
a numbered `D`.** If the note changes what a `D` means, what it requires, or who it binds,
stop — that is a new standing decision, not a finding. **A finding that fails that test is
not trimmed until it passes; it is written up as the standing decision it actually is.**

| A finding that is… | Goes to |
|---|---|
| the analysis behind the decision | `research/` |
| still an open question | `OPEN_QUESTIONS.md`, as a Q-row (G7) |
| how the decided thing works | the domain doc |
| a fact about *this decision* that would otherwise be rediscovered | **here** |

Each appended finding takes a Version Tracking row (`AGENTS.md` §7) and a `log_book/` row
(§1).

---

> **Before you finish — drafting (SD-000 G10).** A draft is a proposal, not a decision:
>
> - **A `log_book/` row** naming this file and its `draft` state, per `AGENTS.md` §1.
> - **A row in the `README.md` index**, status Proposed / `draft`.
> - **Q-rows for open items** pointing here, marked proposed — **never** an open-questions
>   table inside this record (SD-000 G7).
> - **`## 8. Later findings` — delete the section** unless this record already has one. It
>   is added later, when there is something to add, and never carried empty (SD-000 G9).
> - **Do not** update `SETTLED.md`, run the §5 sweep, edit downstream documents, or retire
>   a superseded record — those are acceptance-time acts (G10), and running them now
>   applies a decision the owner has not made.
>
> **On acceptance** — the decision owner ratifies, and all of this happens in that session:
>
> - **Status → Accepted / `decided` in both places**; the header **Date** advances to the
>   acceptance date. A Version Tracking row records the flip.
> - **`SETTLED.md` updated** — constraint rows added to "Active constraints", closed-off
>   options added to "Ruled out". A decision not in the ledger will not be read (SD-000 G5).
> - **Register reconciled** — §5 above, completed, not deferred (SD-000 G6), across **both**
>   the Open and Closed tables.
> - **The §6 "What must now change" edits are applied**, or a named owner and date recorded.
> - **The superseded record, if any**, gets `Status: Superseded`, its **Superseded by**
>   field filled, front matter `status: superseded`, and its constraint rows moved to the
>   superseded table in `SETTLED.md`.
> - **A `decision` row in the day's `log_book/` CSV** recording the ratification, and the
>   index row updated to Accepted.
>
> Delete this block before committing.

## Version Tracking

| Version | Date | Author | Description |
|---------|------|--------|-------------|
| 1.0 | YYYY-MM-DD | <AGENT_NAME> | Initial record. <What is settled and what it rules out, in enough detail that a reader can decide whether to open the diff.> |
