---
title: "Open Questions — <PROJECT_NAME>"
aliases:
  - OPEN_QUESTIONS
  - Q-register
area: meta
type: register
status: active
version: "1.0"
created: <YYYY-MM-DD>
updated: <YYYY-MM-DD>
tags:
  - register
  - planning
  - decisions
related:
  - "[[AGENTS]]"
  - "[[SETTLED]]"
  - "[[project_management/decisions/README]]"
description: "Live register of pending decisions and unknowns for <PROJECT_NAME>, with the constraints already bounding each and an archive of closed questions and how each closed."
created_by: <AGENT_NAME>
---

# Open Questions — <PROJECT_NAME>

Live register of pending definitions, decisions, and unknowns. Governed by `AGENTS.md` §3.

This file is the **broadening** pole of the project: as work proceeds, questions accumulate
and the space of possible futures grows. [`SETTLED.md`](SETTLED.md) is the **narrowing**
pole — what has been decided and what work must align to. Neither works without the other.

Add items as they arise; move to **Closed** (don't delete) when they close, and log a
`resolved` row in `log_book/`.

**Scope (register, not analysis).** The Q-table is the only structure under the Open
heading. Each row carries the question, the decision needed, what it blocks, and the
constraints already bounding it. Rationale, alternatives tables, impact maps, and
sub-decisions live in a referenced research or spec doc — not in this register. **No Q-row
may introduce its own `###` (or deeper) sub-section here.** Full rule and test in
`AGENTS.md` §3.

**Numbering.** Questions are numbered `Q01`, `Q02`, … in the order raised. **IDs are
stable and never reused**, including after a question closes and moves down. A question
that splits keeps its number and takes a letter — `Q07a`, `Q07b` — so a citation in an
older document still resolves.

**Categories** are free but consistent; reuse: `scope`, `legal`, `budget`, `ops`,
`policy`, `process`, `vendor`, `risk`, `meta`.

---

## Open

The **`Constrained by`** column names the standing-decision constraints that already bound
this question (`AGENTS.md` §9). A question sitting inside two or three constraints is a much
smaller question than it looks — read them before working it, and do not propose an answer
that a constraint has already ruled out.

| # | Raised | Category | Question | Blocks / affects | Constrained by |
|---|--------|----------|----------|------------------|----------------|
| Q01 | <YYYY-MM-DD> | scope | *(Example — delete.)* Which of the three candidate scopes is in for the first milestone? Options and costings are in `research/scope_options.md`; the decision needed is a single pick plus the cut list. | First milestone plan, budget, `project_management/plans/` | — |
| Q04 | <YYYY-MM-DD> | vendor | *(Example — delete.)* **Narrowed by SD-001.** Which annual tier for vendor B? Contract *length* is fixed at one year by SD-001 D2 — only the tier is open. | Budget, renewal window | SD-001 D1, D2 |
| Q05 | <YYYY-MM-DD> | risk | *(Example — delete.)* **Raised by SD-001 D2.** The export-and-restore drill against real data needs a scheduled owner and a date before the renewal window. | SD-001 D2 conformance, renewal decision | SD-001 D2 |

## Pointers to supporting analysis

> One short subsection per question whose analysis lives elsewhere. **A pointer says
> where the analysis is — it does not summarise it.** One or two sentences naming the
> doc path and what lives there, then stop. Past ~700 characters it has become a
> summary, and the material belongs in the referenced doc (`AGENTS.md` §3).

### Q04 — Vendor comparison (pointer)

*(Example — delete.)* The full comparison — three candidates scored on cost, lock-in,
support and exit path — is in `research/vendor_comparison.md` §6. The vendor choice it fed
is settled in `[[SD-001]]`; this row tracks only the residual tier question.

## Closed

> Closed questions are **records, not analyses**. The `Decision` cell states what happened
> and points at where it is written down; it does not re-argue it. Rows are moved here,
> never deleted — an old document citing `Q03` must still resolve.

**`Disposition` says how a question closed**, and the four are not interchangeable
(`AGENTS.md` §3):

| Disposition | Meaning |
|---|---|
| `answered` | Someone decided it. The `Ref` points at the decision. |
| `moot` | A standing decision closed off the fork, so the question is no longer askable. **Nobody answered it** — recording it as `answered` sends the next reader looking for reasoning that does not exist. |
| `superseded` | It *was* answered, and a later standing decision overturned that answer. Applied to a row already sitting here; see below. |
| `withdrawn` | It turned out not to matter, or rested on a premise that proved false. |

**Superseding a closed row.** When a decision reverses something already closed, do not
rewrite the original decision text and do not move the row. Set `Disposition` to
`superseded`, **prepend** a note to the `Decision` cell in the form
*"**Superseded by SD-00N D\<n\> (YYYY-MM-DD):** \<what changed\>"*, and add the record to
`Ref`. The original text stays behind the note — what was decided then is why the project
looks the way it does now.

This is the cheapest correction in the system and the easiest to skip, because a closed
question feels finished. A reversed row left unmarked is the register asserting something
untrue to every reader who does not happen to open the record that reversed it.

| # | Raised | Closed | Disposition | Category | Decision | Ref |
|---|--------|--------|-------------|----------|----------|-----|
| Q02 | <YYYY-MM-DD> | 2026-07-15 | answered | vendor | *(Example — delete.)* Vendor B selected on the comparison criteria. | `[[SD-001]]` D1 |
| Q03 | <YYYY-MM-DD> | 2026-07-15 | **moot** | vendor | *(Example — delete.)* "Do we keep a fallback vendor warm?" — SD-001 D3 ruled out any parallel integration, so the question no longer arises. Not answered; closed off. | `[[SD-001]]` D3 |
| Q07 | <YYYY-MM-DD> | <YYYY-MM-DD> | **superseded** | vendor | *(Example — delete.)* **Superseded by SD-001 D2 (2026-07-15):** term length is now capped at one year pending the exit drill. — *Original:* three-year term approved for the pricing concession. | `[[SD-001]]` D2 |
| Q06 | <YYYY-MM-DD> | <YYYY-MM-DD> | withdrawn | process | *(Example — delete.)* Rested on a premise that proved false once the comparison was done. | `log_book/<YYYY-MM-DD>.csv` |

## Version Tracking

| Version | Date | Author | Description |
|---------|------|--------|-------------|
| 1.0 | <YYYY-MM-DD> | <AGENT_NAME> | The project's live register of pending definitions, decisions, and unknowns — the broadening pole, holding what is open, what each question blocks, the constraints already bounding it, and an archive of how closed questions closed. |
