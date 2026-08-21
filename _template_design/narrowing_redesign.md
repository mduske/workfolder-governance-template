---
title: "Standing decisions — the narrowing redesign"
area: meta
type: research
status: decided
version: "1.0"
created: 2026-07-27
updated: 2026-07-27
tags:
  - conventions
  - decisions
  - governance
  - research
related:
  - "[[AGENTS]]"
  - "[[SETTLED]]"
  - "[[SD-000]]"
description: "Why the ADR/PM-DEC pair was replaced by a single SD series plus a constraints ledger: the six gaps that stopped it from narrowing, and the design taken."
created_by: Claude
---

# Standing decisions — the narrowing redesign

Design note for the template itself. **Delete `_template_design/` on adoption.**

## The intended function

A project run with AI assistants generates possibilities faster than it resolves them.
Sessions raise questions, surface alternatives, and open forks; the register records all of
it and the log records that each thing happened. Both are **broadening** instruments — they
get longer, never shorter.

The decision feature is supposed to be the **narrowing** instrument. It states what is
settled, work aligns to it, and the register shrinks as questions that led elsewhere are
closed off. An agent should be able to read the settled state, see the boundaries, and
stay inside them without being told case by case.

## What the ADR design was actually doing

It was a Michael Nygard Architecture Decision Record: an archival artifact that explains,
after the fact, why a past choice was made. Written, filed, and consulted rarely. That is a
good form for its own purpose and the wrong form for this one — six gaps followed from it.

### Gap 1 — Backward-looking, with no read-side duty

Section structure was Context / Decisions / What this supersedes / Downstream implications /
Consequences. It answers *"why did we do this?"* Nothing in `AGENTS.md` told an agent to
**read** decisions before proposing anything. Compare §3, which does carry an active duty
("proactively resurface unresolved questions"); the decisions side had no equivalent.

**Fixed by** §9.1 — a read-before-proposing duty, stated first, before the writing
mechanics.

### Gap 2 — No combined current state

To learn what was settled, an agent had to open every record and merge them mentally while
tracking supersessions. That merging *is* the complexity the feature exists to remove, and
it was being paid on every session by every agent.

**Fixed by** `SETTLED.md` — a root-level ledger, one line per constraint, sibling to
`OPEN_QUESTIONS.md`. Two poles, both visible, both read at session start.

### Gap 3 — Nothing swept the register

An ADR named the *documents* it superseded. It said nothing about the *questions* it
invalidated. So the register kept offering questions the project had already settled — and
an agent reading that register would work on them in good faith. This was the single
largest gap: the mechanism the user described ("guide work toward closing those questions
that lead in another direction") was not in the process at all.

**Fixed by** §9.4 / SD-000 G6 — a blocking register sweep. A decision is not accepted until
every question it answers, moots, narrows, or raises has been dispositioned in the same
session.

### Gap 4 — No disposition for a question that became unaskable

The register had Open and Resolved. But a decision that closes off a fork does not *answer*
the questions on that fork — it removes them. Filing those as "resolved" is a false record:
the next reader goes looking for reasoning that was never given.

**Fixed by** the `moot` disposition, alongside `answered` and `withdrawn`, in a renamed
`## Closed` table. `AGENTS.md` §3 and SD-000 G6 both state that collapsing `moot` into
`answered` is a defect.

### Gap 5 — Alignment was invisible

"What this supersedes" listed documents needing change, per record. There was no aggregate
answer to "are we aligned?" — a reader would have to open every ADR and check each table.

**Fixed by** the `Conformance` column in the ledger (`aligned` / `pending` / `drifting`),
plus the rule that closing a drift gap comes before new work in that area.

### Gap 6 — The question's own constraints were invisible

An open question gave no signal about how much of it was already fenced in. A question that
looks wide open may in fact have three constraints bounding it, leaving a narrow residual.

**Fixed by** the `Constrained by` column on open rows. Narrowing a question without closing
it became a first-class outcome of the sweep, rather than an unrecorded one.

## The naming problem

"ADR" carried two wrong signals for a non-code-centric project. **Architecture** is a
software term. **Record** frames the artifact as archival — something you file, not
something you obey.

**Standing decision** was chosen because "standing" is precisely the property that matters:
it remains in force until explicitly revoked. It reads correctly in the sentences people
actually write — *"SD-004 settles this"*, *"that contradicts a standing decision"*, *"is
that still standing?"* — none of which work with "record."

Alternatives considered: `DIR` (Directive) — accurate but more top-down in tone than the
project's working style; `GD` (Governing Decision) — neutral but abstract, and gives no
signal about whether an old one is still in force; keeping `ADR` — zero migration, but the
name keeps pulling the artifact back toward archival software documentation, which is the
drift being corrected.

## One series instead of two

`PM-DEC` (delivery) and `ADR` (substance) were collapsed into one `SD` series with a
`class` field.

A delivery decision narrows the option space exactly as a substantive one does — "workstream
C is deferred out of milestone 1" removes options from the table as firmly as any vendor
choice. Splitting them meant an agent checking alignment had to consult two places, and the
boundary was arguable in enough real cases ("is cutting this scope or sequencing?") to
generate friction with no payoff. `class` (`substance` / `policy` / `delivery` / `process`)
keeps the distinction available for filtering without splitting the lookup.

## What was deliberately not changed

- **The register stays the only home for pending work.** SD-000 G7 keeps the prohibition on
  record-local open-questions tables. The temptation is stronger now that records carry more
  structure, so the rule is restated in three places.
- **The ledger is an index, not a source of truth.** Same relationship `log_book/` has to
  the documents it points at. Where ledger and record disagree, the record wins. This is
  what keeps the second surface from becoming a second version of the truth.
- **Records stay short.** More sections, not more words. "What this rules out" and "Register
  reconciliation" are tables, and the analysis still lives in `research/`.
- **`log_book/` is unchanged.** It records that a decision happened; the ledger records what
  it constrains. No overlap.

## Known risks

- **The ledger can decay.** It is maintained by hand, and a project that stops updating it
  is worse off than one that never had it — an agent will trust a stale ledger. The
  index-not-source-of-truth rule limits the damage; the one-month check in `SETUP.md` is the
  only active defence.
- **The blocking sweep adds friction to accepting a decision.** That is intentional — the
  cost lands on the person with the most context at the moment they have it — but it is real,
  and a project under time pressure will be tempted to defer it. Deferring it is how the
  register re-accumulates settled questions.
- **`class` may prove too coarse or too fine.** Four values is a guess. It costs one front
  matter field to change.

## Version Tracking

| Version | Date | Author | Description |
|---------|------|--------|-------------|
| 1.0 | 2026-07-27 | Claude | Initial analysis. Six gaps between the ADR/PM-DEC design and the intended narrowing function — no read-side duty, no combined current state, no register sweep, no `moot` disposition, invisible alignment, invisible per-question constraints — each with the fix taken. Records the naming rationale for "standing decision" against three alternatives, the case for collapsing two series into one classed series, four things deliberately left unchanged, and three known risks. |
