---
title: "Governance template"
area: meta
type: readme
status: active
version: "1.0"
created: <YYYY-MM-DD>
updated: <YYYY-MM-DD>
tags:
  - governance
  - conventions
  - index
  - template
related:
  - "[[SETUP]]"
  - "[[AGENTS]]"
  - "[[OPTIONAL_MODULES]]"
  - "[[OPEN_QUESTIONS]]"
  - "[[log_book/README]]"
  - "[[front_matter/README]]"
  - "[[project_management/decisions/README]]"
  - "[[kaizen/README]]"
description: "A portable, domain-neutral governance starting point for projects run with one or several AI assistants: decision log, open-questions register, decision records, document metadata, and the Kaizen register."
created_by: <AGENT_NAME>
---

# Governance template

A portable starting point for running a project with **one or several AI assistants**,
where the work is documents and decisions rather than code.

It solves six problems that show up in every long-running AI-assisted project:

| Problem | Answer | Where |
|---|---|---|
| Decisions get made in chat and vanish | An append-only daily log that indexes *that* a decision happened and points at the file | `log_book/` — `AGENTS.md` §1 |
| Open questions get silently dropped | One register, project-wide, that nothing else is allowed to duplicate | `OPEN_QUESTIONS.md` — §3 |
| Possibilities multiply until nobody knows what is still open | A ledger of what is settled, read before proposing anything, that closes register rows when it lands | `SETTLED.md` — §9 |
| Nobody can tell what was actually decided, or whether it still stands | Binding standing decisions that supersede prior positions and can only be revoked by a later one | `project_management/decisions/` — §9 |
| Documents drift, and you cannot tell what changed or who changed it | Front matter plus a per-document Version Tracking table | `front_matter/` — §6, §7 |
| Recurring friction, agent races and gaps in the governance itself get handled as one-offs, so the pattern never becomes visible | A register of observations about the system of work, where recording costs nothing and carries no obligation to solve | `kaizen/` — §12 |

The load-bearing idea underneath the first five: **append, never rewrite.** Corrections are new
records. A log row, a Version Tracking row, a status report, and a standing decision are immutable
once written; the way to change one is to write the next one.

The sixth is the one that keeps the other five honest: governance that cannot observe its own
failures accumulates them silently.

## Start here

Two paths, same destination. Both scaffolding files delete themselves at the end.

- **[`BOOTSTRAP.md`](BOOTSTRAP.md)** — a prompt you paste into any AI assistant. It
  interviews you, builds the governance from your answers, strips the examples, and
  verifies the result. Fastest, and it captures what is *already* decided and ruled out —
  the part hand-setup usually skips.
- **[`SETUP.md`](SETUP.md)** — the same job by hand. Thirty to sixty minutes. Worth skimming
  either way; it is the reference for auditing what the assistant did.

## What's in the box

```
AGENTS.md                    ← the canonical instruction set; every agent reads it in full
CLAUDE.md                    ← one-line `@AGENTS.md` import, so the two cannot drift
OPEN_QUESTIONS.md            ← the live register of everything pending (broadens)
SETTLED.md                   ← the constraints currently in force (narrows); read before proposing
OPTIONAL_MODULES.md          ← drop-in conduct sections; copy what applies, then delete
README.md                    ← this file
BOOTSTRAP.md                 ← prompt to hand a setup assistant; delete when done
SETUP.md                     ← the manual adoption guide; delete when done

log_book/
  README.md                  ← schema, appending procedure, statement ceiling
  YYYY-MM-DD.csv.example     ← worked example day (delete)

front_matter/
  README.md                  ← metadata standard, vocabularies, agent roster, Version Tracking
  _template.md               ← copy this to start any new document
  obsidian-types.json        ← copy to .obsidian/types.json before first opening the vault

_template_design/            ← why the template looks like this; delete on adoption
  narrowing_redesign.md
  obsidian_alignment.md

project_management/
  README.md
  decisions/
    README.md                          ← conventions + the index of records
    SD-000_standing-decisions-convention.md  ← the rules, as a record
    _SD_template.md                    ← copy this to start a new standing decision
    SD-001_EXAMPLE_vendor-selection.md       ← worked example (delete)
  plans/README.md            ← forward-looking; no TBDs
  status/README.md           ← dated snapshots; never rewritten

kaizen/
  README.md                  ← scope, boundary, and what does not belong here
  KZN-000_kaizen-convention.md  ← the rules, KZ1–KZ10
  KAIZEN.md                  ← the register; ships with three marked example rows (delete)

research/README.md           ← the analysis a Q-row points at
operations/README.md         ← runbooks; delete if nothing is running
```

## How the pieces relate

The system has two poles. **`OPEN_QUESTIONS.md` broadens** — work raises questions, options
multiply, the space of possible futures grows. **`SETTLED.md` narrows** — each constraint
removes options and says what is no longer up for discussion. A project that only broadens
never converges; one that only narrows has stopped thinking.

A single decision moves through all five, each with one job:

1. **`OPEN_QUESTIONS.md`** — this is pending, here's what it blocks, and here are the
   constraints already bounding it.
2. **`research/`** — the working-out. Findings separate from recommendation.
3. **`project_management/decisions/`** — the standing decision: what is settled, what that
   rules out, what must now change.
4. **`SETTLED.md`** — the constraint, indexed, so the next agent finds it in one read
   instead of merging twelve records in their head.
5. **`log_book/`** — one row saying it happened, and which file to open.

Step 3 is not finished until the register has been swept: every question the decision
answers, moots, or narrows is dispositioned in the same session (`AGENTS.md` §9.4). That
sweep is what turns a decision into a narrowing — without it, the register keeps offering
questions the project has already settled, and an agent will work on them in good faith.

The boundaries are enforced by size limits, deliberately: ~300 characters for a log row,
~2,000 for a register row, 150–400 (2,000 hard cap) for a Version Tracking row. When a field starts growing
past its ceiling, that is the signal content has landed in the wrong place — not that the
ceiling is wrong.

## Design notes

**Why numbered sections in `AGENTS.md`.** Documents cite `AGENTS.md §N`. Sections are
therefore **appended, never inserted** — renumbering invalidates citations across the repo,
including in dated snapshots that must not be rewritten.

**Why `AGENTS.md` and `CLAUDE.md` skip Version Tracking.** They are loaded on every
session; a per-version table would burn context on every turn. Their history lives in
`log_book/` and version control.

**Why the multi-agent rules are in the core.** The single-agent case is a special case of
the multi-agent one, and the rules cost nothing when there is only one agent. The reverse —
retrofitting append discipline after two agents have already interleaved badly — costs a
repair pass and an audit.

**Why Kaizen is core rather than an optional module.** The failures it catches — a race, a
drift, a gap in the instructions — are produced *by* the governance and the multi-agent
arrangement, not by any project's subject matter, so every adopter of this template is exposed
to them from day one. It is also the only register that can be told the rules themselves are
wrong. Making it optional would mean shipping a rulebook with no channel for reporting defects
in the rulebook.

**Why a Kaizen row carries no obligation to solve.** `watching` and `accepted` are proper
dispositions, not backlog. If recording an observation implied owing a fix, agents would stop
recording the ones they cannot fix — which are the observations most worth having. Raising is
an andon signal; changing the standard is a separate, deliberate act (`KZN-000` KZ3, KZ6).

**Why worked examples ship with it.** A rule with a good/bad pair attached is followed; a
rule stated abstractly is interpreted. The examples are marked and meant to be deleted.

**Why a decision must say what it rules out.** A record that only states what was chosen
leaves every rejected option looking merely un-chosen — still arguable, still worth a
proposal. Naming the ruled-out options, and what reopening each would require, is what
converts a decision into a boundary. It is also the section a newcomer reads to understand
why the obvious-looking path is not being taken.

**Why the front matter is Obsidian-shaped.** Obsidian is the most likely tool a human will
use to read the same vault, and its Properties system types every property name across the
whole vault on first encounter. Getting the types wrong is not a rendering issue — it turns
the date fields into text, the `related` graph into inert strings, and the Bases queries
into empty results, permanently and silently. Aligning cost nothing and was reversible only
while the template was new. Rationale in `_template_design/obsidian_alignment.md`.

## Version Tracking

| Version | Date | Author | Description |
|---------|------|--------|-------------|
| 1.0 | <YYYY-MM-DD> | <AGENT_NAME> | Map and rationale for the governance template: the six problems it solves and where each is answered, the file layout including `kaizen/`, how a decision moves through the five record types, and the design notes behind the load-bearing choices — including why Kaizen is core rather than an optional module and why a Kaizen row carries no obligation to solve. |
