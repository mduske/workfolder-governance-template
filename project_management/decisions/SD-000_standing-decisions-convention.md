---
title: "SD-000 — Standing decisions convention"
aliases:
  - SD-000
area: project_management
type: decision-record
status: decided
class: process
version: "1.1"
created: <YYYY-MM-DD>
updated: <YYYY-MM-DD>
tags:
  - decisions
  - conventions
  - governance
related:
  - "[[AGENTS]]"
  - "[[SETTLED]]"
  - "[[OPEN_QUESTIONS]]"
  - "[[project_management/decisions/README]]"
  - "[[project_management/decisions/_SD_template]]"
description: "Establishes the SD-<NNN> standing-decision series: what a standing decision is, that it narrows the option space and binds current work, and how it stops binding."
created_by: <AGENT_NAME>
---

# SD-000 — Standing decisions convention

| | |
|---|---|
| **Status** | Accepted |
| **Class** | process |
| **Date** | <YYYY-MM-DD> |
| **Decision owner** | <OWNER_NAME> |
| **Applies to** | The whole <PROJECT_NAME> project |
| **Supersedes** | — |
| **Superseded by** | — |

> Binding per G3/G4 below. Changed or revoked only by a subsequent standing decision
> naming this one.

---

## 1. Context

A project run with AI assistants generates possibilities faster than it resolves them.
Every session raises questions, surfaces alternatives, and opens forks. The register
(`OPEN_QUESTIONS.md`) faithfully records all of it, and the log (`log_book/`) records that
each thing happened. Both are **broadening** instruments: they get longer, never shorter,
and neither tells anyone what is no longer up for discussion.

Left alone, this has a predictable failure. An agent reads a register of forty open
questions, picks up one that was in fact settled three weeks ago, and does careful,
well-documented, entirely wasted work — or worse, quietly re-opens something the owner
considered closed. The register cannot prevent this, because a register of what is *open*
has no opinion about what is *shut*.

What is missing is the **narrowing** instrument: a statement of what is settled that binds
current work, that is cheap to consult, and that actively removes questions from the
register when it lands.

A conventional Architecture Decision Record does not do this job. It is an archival form —
it explains, later, why a past choice was made. It is written after the fact, filed, and
consulted rarely. The artifact needed here is read *before* work, not after it, and its
value is in what it forbids as much as what it records.

## 2. Decisions

### G1 — One classed series, `SD-<NNN>`

Standing decisions are filed as `SD-<NNN>_<short-slug>.md` in
`project_management/decisions/`, in a single numbered series. Each carries a `class` in
front matter:

| Class | Covers |
|---|---|
| `substance` | What the thing is: scope, design, vendor, data, capability. |
| `policy` | Rules binding conduct — the project's, its users', or its operators'. |
| `delivery` | Sequencing, prioritization, scope cuts, deferrals. |
| `process` | How the project itself is run, including this record. |

**One series, not two.** A delivery decision narrows the option space exactly as a
substantive one does, and the boundary between them is arguable in enough real cases
("is deferring this a scope cut or a sequencing call?") to generate friction with no
payoff. An agent asking "what is settled?" gets one lookup. The `class` field preserves
the distinction for anyone who wants to filter on it.

### G2 — A standing decision narrows; that is its function

A standing decision is not a record of the past. It is a **constraint on the present**. It
states what is settled, and by doing so removes options from the table.

Every record therefore carries a **"What this rules out"** section naming the options now
closed and what reopening each would require. A record that rules nothing out has not
narrowed anything and is probably a `log_book/` row.

The test for writing one is not "was this important?" but **"does work now have to align
to this?"**

### G3 — Accepted decisions bind, and supersede prior positions

An accepted standing decision is the authoritative statement of its subject. It supersedes
any earlier position on the same ground — a closed `OPEN_QUESTIONS.md` row, a policy
section, a spec, a published clause, a research recommendation — whether or not that
earlier material is named.

Where another document conflicts with an accepted standing decision, **the decision is what
was settled** and the other document is out of date until corrected.

Because the correction is not instant, every record carries a **"What must now change"**
section naming the documents and workstreams that must move, and `SETTLED.md` marks the
corresponding constraint `drifting` until they have. The gap between deciding and
conforming is normal; the gap being invisible is not.

### G4 — Only a later standing decision can change or revoke one

An accepted record is immutable in substance. It is not edited to say something different
and it is not deleted.

To change a decision, write a **new** record naming the one it replaces in its
**Supersedes** field and explaining what changed and why. The superseded record then has
its **Status** set to `Superseded`, its **Superseded by** field filled in, front matter
`status: superseded` (`AGENTS.md` §6), and its constraint rows moved to the "Superseded
constraints" table in `SETTLED.md`. Its body is left intact.

Permitted edits to an accepted record: typo fixes, broken links, and status/supersession
metadata. Each is a Version Tracking row, not a rewrite.

### G5 — `SETTLED.md` is the combined current state

The constraints set by every active record are indexed in `SETTLED.md` at the project
root — one line per constraint, cited as `SD-<NNN> D<n>`, with the class, the date it came
into force, a link to the record, and a conformance value.

**Agents read `SETTLED.md` before proposing anything** (`AGENTS.md` §9.1). The purpose is
that nobody should have to open twelve records and merge them mentally to learn what they
are allowed to propose. Constraints apply **together**; the settled state is their
combination, not the newest record alone.

**The ledger is an index, not a second source of truth.** Where a ledger row and its record
disagree, the record is authoritative and the row is corrected — the same relationship
`log_book/` has to the documents it points at.

### G6 — Accepting a decision is not complete until the register is reconciled

This is the step that converts a decision into a narrowing, and it is **blocking**: the
decision is not accepted until it is done, in the same session.

Walk **both tables** in `OPEN_QUESTIONS.md` — Open and Closed — and disposition every row
the decision touches: `answered`, `moot`, narrowed to its residual, `superseded`, or newly
raised. The full table is in `AGENTS.md` §9.4.

Three of those need care:

- **`answered` versus `moot`** is load-bearing and must not be collapsed. An answered
  question was decided. A moot question was never answered — the decision closed off the
  fork that made it a question at all. Recording the second as the first sends the next
  reader looking for reasoning that does not exist.
- **`superseded` applies to the Closed table**, which is the half everyone skips because a
  closed question feels finished. A decision that overturns an earlier answer leaves that
  row asserting something no longer true; it is marked in place, with a supersession note
  prepended to the decision text and the record named in `Ref`. The original text is never
  rewritten — what was decided then is why the project looks the way it does now.

A deferred sweep is precisely how a register accumulates questions contradicting what has
already been settled — and an agent reading that register will work on them in good faith.

### G7 — Open questions stay in `OPEN_QUESTIONS.md`

A standing decision may be accepted while carrying unresolved items, and usually will be —
waiting for total closure means nothing gets recorded.

Those items are registered as Q-rows in `OPEN_QUESTIONS.md` per `AGENTS.md` §3, pointing at
the record. **A standing decision does not carry its own open-questions table.** The
register is the single place a reader looks to see what is pending across the project, and
a record-local table hides work from it.

The record may state, inside a decision, what it explicitly defers — that is part of the
decision. The *tracking* of that deferral belongs to the register.

### G8 — The surrounding conventions are unchanged

This record adds a document type and a ledger. It does not replace anything in
`AGENTS.md`, and where the two appear to overlap, `AGENTS.md` governs:

| Concern | Governed by |
|---|---|
| That a decision happened, and where to read it | `log_book/` CSV row — `AGENTS.md` §1 |
| What is still pending | `OPEN_QUESTIONS.md` — §3 |
| What is currently in force | `SETTLED.md` — §9.1 |
| Where a document lives | §4 |
| Front matter | §6 |
| Body-level change history | `## Version Tracking` — §7 |
| Encoding and line endings | §8 |
| The summary of these rules, for every agent | §9 |
| The analysis behind a decision | `research/` |
| How the decided thing actually works | the domain doc |

A standing decision is therefore short. It states what is settled, what that rules out,
what it displaces, and what must now change. It is not the research doc and not the spec.

### G9 — A record may accrue later findings without being reopened

G4 makes an accepted record immutable in substance, which is right and which creates a
problem: records attract facts *after* ratification. A caveat surfaces in use. A constraint
bites differently than expected. A question gets asked every few months because the answer
lives in someone's memory rather than in the record.

None of those has a good home. Re-deciding is disproportionate — the decision is not
changing. `research/` holds analysis, not caveats. Left unwritten, the same question is
re-asked and re-answered indefinitely, which is the cost this whole system exists to avoid.

A record may therefore carry an optional **`## Later findings`** section, placed **last in
the body, before `## Version Tracking`**. Entries are dated and append-only:

> **YYYY-MM-DD —** What was found, and what it means for a reader of this record.

**The limit is the whole rule.** A finding records what was *discovered*. It never restates,
qualifies, narrows, or extends a numbered `D`.

> **Test:** if the note changes what a `D` means, what it requires, or who it binds, it is a
> new standing decision — not a finding.

This is deliberately narrow, because an appendable section is the obvious route by which
decision revision re-enters a series built to forbid it (**G4**). **A finding that fails the
test is not trimmed until it passes; it is written up as the standing decision it actually
is.** That is the sentence an author under time pressure will be tempted to ignore.

**What belongs elsewhere.** This is not a second home for material **G8** already places:

| A finding that is… | Goes to |
|---|---|
| the analysis behind the decision | `research/` |
| still an open question | `OPEN_QUESTIONS.md`, as a Q-row (**G7**) |
| how the decided thing works | the domain doc |
| a fact about *this decision* that would otherwise be rediscovered | **here** |

**Mechanics.** Appending a finding is a permitted edit under **G4** — its fourth class — and
takes a Version Tracking row (`AGENTS.md` §7) and a `log_book/` row (§1) like any other edit
to an accepted record. The section is omitted while empty rather than carried as a
placeholder; an empty heading invites filler.

This follows the [MADR template](https://adr.github.io/madr/)'s optional **"More
Information"** section, which exists for the same purpose — evidence, confirmation, and
revisit notes accumulated after the outcome was chosen. The name differs because *later
findings* says when the material arrives, and therefore what it may not do.

### G10 — A record is drafted as a proposal, and takes effect only on acceptance

A new standing decision is written as **`draft`** (header **Status**: Proposed) and stays
there until the decision owner accepts it. A draft is a proposal: it is not binding,
**G3** does not yet apply, it rules nothing out, and no other document changes on the
strength of it.

| At drafting | At acceptance (the decision owner ratifies — same session) |
|---|---|
| File from `_SD_template.md`, `draft` / Proposed in both status places. | Status flips to `decided` / Accepted in both places; the header **Date** advances to the acceptance date. |
| Index row, a `log_book/` row naming the file and its `draft` state, Q-rows for open items marked proposed. | `SETTLED.md` gains the constraint and ruled-out rows (**G5**); the **G6** sweep runs across both register tables; the "What must now change" edits are applied; any superseded record is retired (**G4**); a `decision` row records the ratification. |

A record created as Accepted has been ratified by its author, who is not the decision
owner. The template defaults to `draft`; the ledger rows, the sweep and the downstream
edits are what a decision *does*, and they must not run ahead of it.

## 3. What this rules out

| Ruled out | Reopening requires |
|---|---|
| A second, parallel decision series alongside `SD`. | A standing decision superseding G1. |
| Decision records that carry their own open-questions tables. | A standing decision superseding G7. |
| Accepting a decision and reconciling the register later. | A standing decision superseding G6. |
| Editing an accepted decision to say something different. | Nothing — this is never available; write a superseding record instead (G4). |
| Using a later finding to qualify, narrow or extend a `D`. | Nothing — that is a new standing decision, not a finding (G9). |
| Creating a record as Accepted, or applying its effects (ledger rows, sweep, downstream edits) before acceptance. | A standing decision superseding G10. |

## 4. What this supersedes

| Document | Current state | Required change |
|---|---|---|
| — | — | *Nothing — this is the first record in the series.* |

## 5. What must now change

Nothing retroactively — this record is adopted at the start of the project, so there is no
prior practice to correct. It does require these four to exist and stay in step, and a
project missing any of them is not running this convention:

| What | Role |
|---|---|
| `AGENTS.md` §9 | The rules every agent loads each session — the read-side duty and the blocking sweep. |
| `SETTLED.md` | The combined constraints ledger, read before proposing anything (G5). |
| `OPEN_QUESTIONS.md` | The register the sweep reconciles against, with `Constrained by` on open rows and dispositions on closed ones (G6). |
| `project_management/decisions/README.md` | This folder's conventions and the index of records. |

## 6. Consequences

**Positive**

- An agent can learn what it is allowed to propose by reading one file, before doing any
  work, rather than by inferring it from a decision archive.
- A settled decision actively removes questions from the register instead of sitting beside
  them, so the register shrinks as the project converges rather than only growing.
- The `moot` disposition records the difference between "we decided this" and "this stopped
  being a question", which is otherwise lost.
- Drift between deciding and conforming becomes a tracked state rather than an unwritten
  one.

**Negative / accepted trade-offs**

- The blocking sweep makes accepting a decision more expensive. That is the intended
  trade: the cost lands on the person with the most context, at the moment they have it.
- `SETTLED.md` is a second surface that can decay. G5's index-not-source-of-truth rule and
  the ledger's own review prompt are the mitigation; neither is automatic.
- Judgement is required on G2. Too broad and the ledger fills with things nobody needs to
  align to; too narrow and the decisions that matter go unrecorded — which is the failure
  this record exists to fix.
- One series means the ledger mixes delivery and substance. The `class` field makes them
  separable, but the default view is combined.

## Version Tracking

| Version | Date | Author | Description |
|---------|------|--------|-------------|
| 1.0 | <YYYY-MM-DD> | <AGENT_NAME> | Initial record. Establishes the single classed `SD-<NNN>` series (G1), that a standing decision's function is to narrow and it must name what it rules out (G2), that accepted decisions bind and supersede prior positions with drift tracked rather than hidden (G3), that only a later decision can revoke one (G4), that `SETTLED.md` is the combined current state and an index rather than a second source of truth (G5), that reconciling the register is blocking and the answered/moot distinction must not be collapsed (G6), that open questions stay in the register (G7), and that `AGENTS.md` governs everything surrounding the record (G8). Context section states the failure being prevented: an agent working in good faith on a register question that was settled weeks earlier. |
| 1.1 | <YYYY-MM-DD> | <AGENT_NAME> | **G10 added: a record is drafted as a proposal and takes effect only on acceptance.** Drafting produces the file, index row, log row and proposed-flagged Q-rows; the ledger rows, the G6 sweep, the downstream edits and any supersession retirement are acceptance-time acts, so a decision's effects never precede the decision. The template now defaults to `draft` / Proposed, and "What this rules out" gained the matching row. G1–G9 untouched. |
