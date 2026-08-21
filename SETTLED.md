---
title: "Settled — <PROJECT_NAME> constraints in force"
aliases:
  - SETTLED
  - constraints-ledger
area: meta
type: register
status: active
version: "1.0"
created: <YYYY-MM-DD>
updated: <YYYY-MM-DD>
tags:
  - register
  - decisions
  - governance
related:
  - "[[AGENTS]]"
  - "[[OPEN_QUESTIONS]]"
  - "[[SD-000]]"
description: "Live ledger of every constraint currently in force on <PROJECT_NAME>, with its source standing decision and whether the work is yet aligned to it."
created_by: <AGENT_NAME>
---

# Settled — <PROJECT_NAME> constraints in force

**What current work must align to.** Governed by `AGENTS.md` §9.

This file and `OPEN_QUESTIONS.md` are the two poles of the project. The register
**broadens** — questions accumulate, options multiply, and the space of possible futures
grows. This ledger **narrows** — every row removes options from the table and says what is
no longer up for discussion.

**Read this before proposing anything.** A proposal that conflicts with an active
constraint is not a proposal; `AGENTS.md` §2 applies — name the constraint, say what your
input implies, and ask. Do not route around a constraint silently, and do not present a
ruled-out option as though it were still open.

**Constraints apply together.** The settled state is the *combination* of every active row
below, not the most recent one alone. Where two seem to conflict, that is a defect: raise
it as a question and stop.

**This ledger is an index, not a source of truth.** Each row is one line pointing at the
standing decision that set it — the reasoning, the alternatives, and the exact wording live
there. If a row and its record disagree, **the record is authoritative** and the row is
corrected. Same discipline as `log_book/`.

---

## Active constraints

One row per constraint, not per record — a single standing decision usually sets several.
Cite them as `SD-001 D2`.

| Constraint | Statement | Class | Since | Source | Conformance |
|---|---|---|---|---|---|
| SD-001 D1 | *(Example — delete.)* Vendor B is the selected provider for \<capability\>. | substance | 2026-07-15 | [[SD-001]] | aligned |
| SD-001 D2 | *(Example — delete.)* No commitment longer than one annual term until the exit-path drill has passed. | substance | 2026-07-15 | [[SD-001]] | drifting |
| SD-001 D3 | *(Example — delete.)* No parallel fallback integration is maintained. | substance | 2026-07-15 | [[SD-001]] | aligned |

### Conformance values

| Value | Meaning | What it obliges |
|---|---|---|
| `aligned` | Every document and every piece of work reflects this constraint. | Nothing. |
| `pending` | Decided, but the work it requires has not started. | Named in a plan with an owner, or it is drifting in disguise. |
| `drifting` | One or more documents or workstreams still say or do something else. | **Closing the gap comes before new work in that area.** The record's "What must now change" table names what is outstanding. |

A ledger with everything permanently `aligned` is not being read honestly. Drift is normal
between deciding and rewriting — what is not normal is drift nobody has written down.

## Ruled out

Options that are explicitly off the table, and the constraint that removed them. This
section exists so a reader — human or agent — can see *why* an obvious-looking path is not
being proposed, without opening every record.

| Ruled out | By | Reopening requires |
|---|---|---|
| *(Example — delete.)* Vendor A, including as a standby integration. | SD-001 D1, D3 | A new standing decision superseding SD-001. |
| *(Example — delete.)* Multi-year pricing commitments before the exit drill. | SD-001 D2 | The drill passing (Q05), then a new standing decision. |

## Superseded constraints

Constraints no longer in force. Kept, never deleted — knowing what *stopped* being true is
as load-bearing as knowing what is true, and old documents cite these IDs.

| Constraint | Was | In force | Superseded by | Note |
|---|---|---|---|---|
| — | — | — | — | *No superseded constraints yet.* |

## Version Tracking

| Version | Date | Author | Description |
|---------|------|--------|-------------|
| 1.0 | <YYYY-MM-DD> | <AGENT_NAME> | Initial ledger: active-constraints table with the three conformance values, the "Ruled out" section naming closed-off options and what reopening each would require, and the superseded-constraints archive. Worked example rows drawn from SD-001 to delete on adoption. |
