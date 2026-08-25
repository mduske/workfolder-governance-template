---
title: "SD-001 — Vendor selection for <capability> (EXAMPLE)"
aliases:
  - SD-001
area: project_management
type: decision-record
status: decided
class: substance
version: "1.0"
created: 2026-07-15
updated: 2026-07-15
tags:
  - decisions
  - vendor
  - budget
related:
  - "[[SD-000]]"
  - "[[SETTLED]]"
  - "[[OPEN_QUESTIONS]]"
description: "EXAMPLE RECORD — delete on adoption. Settles vendor B for <capability>, rules out vendor A and multi-year terms, and supersedes the interim position in the first-milestone plan."
created_by: <AGENT_NAME>
---

# SD-001 — Vendor selection for \<capability\> (EXAMPLE)

> **This is a worked example shipped with the governance template.** It exists to show the
> shape, length, and tone of a well-formed standing decision — in particular §3, §5, §6 and
> §8, which are what make it a constraint rather than a record. **Delete this file on
> adoption** and start your real SD-001 from `_SD_template.md`.
>
> **It carries three Version Tracking rows on purpose** — unlike every other file in the
> template, which ships at 1.0. This one simulates a *record with a history*: two later
> findings were appended after ratification, and SD-000 G9 requires each to take a Version
> Tracking row. A version table stopping at 1.0 while §8 carries August entries would
> demonstrate skipping the mechanic this file is teaching. **Do not "correct" it back to a
> single row.**

| | |
|---|---|
| **Status** | Accepted |
| **Class** | substance |
| **Date** | 2026-07-15 |
| **Decision owner** | <OWNER_NAME> |
| **Applies to** | All \<capability\> work, from the first milestone onward |
| **Supersedes** | The interim "vendor A, provisionally" position in `project_management/plans/first_milestone.md` §4 |
| **Superseded by** | — |
| **Governed by** | [SD-000](SD-000_standing-decisions-convention.md) |
| **Open items** | Q04 (residual tier question), Q05 (exit-path drill) in `OPEN_QUESTIONS.md` |

> Binding per SD-000 G3/G4. Changed or revoked only by a subsequent standing decision
> naming this one.

---

## 1. Context

\<capability\> is on the critical path for the first milestone and cannot be built in-house
within the window. Three vendors were scored on cost, lock-in, support, and exit path; the
comparison and the recommendation are in `research/vendor_comparison.md` §6.

A provisional preference for vendor A was written into the first-milestone plan §4 before
the comparison was done, on the strength of a single demo. Three register questions had
since accumulated around it — pricing tier, contract length, and whether to keep a fallback
integration — none of which are answerable while the vendor itself is unsettled. That is
the pattern this record exists to break: forks multiplying underneath an unmade decision.

## 2. Decisions

### D1 — Vendor B is the selected provider for \<capability\>

B is chosen on the four criteria in the comparison. It is not the cheapest at list price;
it wins on exit path and support responsiveness, both weighted above unit cost because a
mid-project migration would cost more than the price delta over two years.

### D2 — No commitment longer than one annual term until the exit path is tested

No multi-year term is signed until the export-and-restore drill (Q05) has been run against
real data. The price concession offered for three years is declined: the concession is
smaller than the cost of being wrong.

### D3 — No parallel fallback integration is maintained

A standby vendor A integration was considered and is ruled out. It doubles the surface to
maintain for a scenario the Q05 drill is designed to make unnecessary. If the drill fails,
that is a new decision and a new record.

## 3. What this rules out

| Ruled out | By | Reopening requires |
|---|---|---|
| Vendor A, in any role including standby. | D1, D3 | A superseding standing decision. |
| Vendor C. | D1 | A superseding standing decision. |
| Multi-year pricing commitments. | D2 | The Q05 drill passing, then a new standing decision. |
| A dual-vendor architecture for \<capability\>. | D3 | A superseding standing decision. |

## 4. What this supersedes

| Document | Current state | Required change |
|---|---|---|
| `project_management/plans/first_milestone.md` §4 | Names vendor A as the provisional choice. | Replace with vendor B; cite this record. |
| `research/vendor_comparison.md` | Ends at a recommendation, unratified. | Add a line noting the recommendation was accepted as SD-001 D1. |

These documents are **not** edited by this record. Each is corrected by whoever next
touches it; until then, this record is what was settled.

## 5. Register reconciliation

| Q# | Disposition | Note |
|---|---|---|
| Q02 | answered | "Which vendor?" settled by D1. |
| Q03 | **moot** | "Do we keep a fallback vendor warm?" — D3 closed the fork. Nobody answered it; it stopped being a question. |
| Q04 | narrowed | Was "what contract shape and length?" Now "which annual tier?" — length is fixed by D2. `Constrained by` set to SD-001 D2. |
| Q05 | raised | The export-and-restore drill D2 depends on: owner and date needed before the renewal window. |
| Q07 | **superseded** | Was closed `answered` — three-year term approved for the pricing concession. D2 reverses it. Annotated in place in `## Closed`, original text intact, `Ref` now names this record. |

Five rows touched: two closed, one shrunk, one corrected, one raised. That ratio is what a
standing decision is for — the register is shorter and truer after this record than before
it.

Note that Q07 was found in `## Closed`, not `## Open`. It would have been missed by a sweep
that only walked the open table, and the register would have gone on showing an approved
three-year term that D2 had already ruled out.

## 6. What must now change

| What | Change | Owner | Status |
|---|---|---|---|
| `project_management/plans/first_milestone.md` §4 | Vendor A → B; budget line to B's annual list price plus onboarding. | <OWNER_NAME> | pending |
| First-milestone schedule | Absorb ~2 weeks of onboarding at the front; end date moves out by the same 2 weeks, not hidden. | <OWNER_NAME> | pending |
| Q05 drill | Scheduled owner and date, before the renewal window rather than after. | <OWNER_NAME> | pending |

D2's constraint is marked `drifting` in `SETTLED.md` until the plan reflects it.

## 7. Consequences

**Positive**

- The exit path is a stated, tested property rather than an assumption.
- One citable constraint replaces a provisional line in a plan that three other documents
  had already started echoing.
- Three register questions closed or narrowed in one pass.

**Negative / accepted trade-offs**

- Higher unit cost than vendor A, knowingly accepted for the exit path.
- Declining the multi-year concession costs real money if the drill passes and B is kept.
  Accepted as the price of optionality.
- Two weeks of schedule, absorbed at the front of the milestone.

## 8. Later findings

*(Example — delete with the rest of this file. It exists to show what a finding looks like
in place, and what it is careful not to do.)*

> **2026-08-03 —** Vendor B's export endpoint is rate-limited to 500 records/minute, which
> the Q05 drill measured at ~6 hours for a full extract. Not a change to D2 — the annual-term
> cap stands exactly as written — but a reader planning the drill window should budget a day,
> not an afternoon. Raised twice by different people before being recorded here.

> **2026-08-14 —** The onboarding fee in §6 is waived for annual commitments, confirmed in
> writing by the vendor. The budget line is therefore lower than this record states; the
> plan has been corrected. Recorded here because the figure in §6 will otherwise be
> re-queried against the invoice.

Note what neither entry does: **neither changes what a `D` requires.** The first would have
been a new standing decision had it concluded "so D2 should allow a longer term"; instead it
records a fact and leaves D2 untouched. That is the line in SD-000 G9.

## Version Tracking

| Version | Date | Author | Description |
|---------|------|--------|-------------|
| 1.0 | 2026-07-15 | <AGENT_NAME> | Initial record. Settles vendor B (D1), caps commitment at an annual term pending the Q05 exit drill (D2), and rules out a parallel fallback integration (D3). Rules out vendors A and C, multi-year terms, and dual-vendor architecture. Supersedes the provisional vendor-A position in the first-milestone plan §4. Register reconciliation closed Q02, mooted Q03, narrowed Q04, and raised Q05. |
| 1.1 | 2026-08-03 | <AGENT_NAME> | Later finding appended: vendor B's export endpoint is rate-limited to 500 records/minute, making the Q05 drill a full-day window rather than an afternoon. No decision text altered — a permitted edit under SD-000 G4/G9. |
| 1.2 | 2026-08-14 | <AGENT_NAME> | Later finding appended: the onboarding fee is waived for annual commitments, confirmed in writing, so the §6 budget line is lower than this record states. No decision text altered. |
