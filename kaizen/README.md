---
title: "kaizen/"
area: meta
type: readme
status: active
version: "1.0"
created: <YYYY-MM-DD>
updated: <YYYY-MM-DD>
tags:
  - kaizen
  - index
  - conventions
  - process
related:
  - "[[AGENTS]]"
  - "[[kaizen/KAIZEN]]"
  - "[[OPEN_QUESTIONS]]"
  - "[[log_book/README]]"
description: "Scope and convention for the kaizen folder: what a Kaizen observation is, rules KZ1–KZ10 covering the six trigger classes, the non-binding-suggestion rule, the row lifecycle and the exit routes, plus the status lifecycle of an analysis document."
created_by: <AGENT_NAME>
---

# kaizen/

## Purpose

**The project's improvement register — observations about the system of work itself.**

A project run with one or several AI assistants, over months, against a written body of
governance reliably produces friction that belongs to no single document: a mistake made a
third time because the first two were fixed quietly, two agents' writes colliding, two
documents drifting out of agreement, an instruction that turns out to be missing at the moment
it is needed, or a rule that costs more than it returns.

`kaizen/` is where those are recorded so a pattern becomes visible before it becomes
expensive. It is named for the Toyota practice of small, continuous, participant-driven
improvement — raised by whoever hit the friction, at the moment they hit it.

## What Kaizen is, in the original sense

Kaizen (改善, "change for the better") is the Toyota Production System's practice of small,
continuous, participant-driven improvement — as against periodic top-down redesign. Four of
its ideas do real work in this convention:

| Idea | What it means here |
|---|---|
| **Gemba** (現場, "the actual place") — improvement comes from where the work happens | The agent that hit the friction records it, at the moment it hit, not a reviewer afterwards. |
| **Andon** — make the problem visible; pulling the cord is not the same as changing the standard | Raising a K-row is cheap and carries no obligation to fix. `KZ3` and `KZ9` keep it that way. |
| **Standardise, then improve** | `AGENTS.md` is the standard. A Kaizen item is a *challenge to the standard*, and stays a challenge until it lands in the standard — not before (`KZ3`). |
| **Muda / mura / muri** — waste, unevenness, overburden | The three ways governance itself fails: rework, agents diverging under one instruction, and a rule too heavy to comply with. Class **`burden`** exists for the third, the one most likely to go unspoken. |

**No-blame is not politeness here, it is accuracy** (`KZ5`). A race between two agents is a
property of the write protocol, not of either agent. A rule that produced divergent behaviour
is an under-specified rule. Naming an agent as the cause records the wrong subject.

### Sources

| Source | What it is |
|---|---|
| Imai, M. (1986), *Kaizen: The Key to Japan's Competitive Success*, McGraw-Hill | The book that introduced Kaizen as a management method to the West. |
| Imai, M. (1997), *Gemba Kaizen: A Commonsense, Low-Cost Approach to Management*, McGraw-Hill | The gemba principle — improvement at the actual place of work. |
| Kaizen Institute — <https://kaizen.com/what-is-kaizen/> | Imai's own definition and the publication dates. |
| Toyota UK — <https://mag.toyota.co.uk/toyota-production-system-glossary/> | Working definitions of *muda*, *mura*, *muri*, *jidoka*, *andon*, *genchi genbutsu*. |

Upstream is guidance; this document is the rule. Where they differ, `KZ1`–`KZ10` govern here.

## Contents

| File | What it is |
|---|---|
| [`KAIZEN.md`](KAIZEN.md) | **The register.** Rolling `K`-numbered rows, `## Open` and `## Closed`. This is the file you write to. Ships with three marked example rows — delete them before first real use. |
| `<Topic>_Kaizen_Analysis.md` | Optional. Where a single observation needs working out, its analysis lives in its own document here and the K-row links to it (KZ4). |

`AGENTS.md` §12 states the duty in one section and points here. **This README is the rule**
— the same arrangement as `log_book/README.md`, `front_matter/README.md` and
`research/README.md`, each of which carries its own folder's convention.

Rows are `K1`, `K2`, … — the parallel of `Q`-rows in `OPEN_QUESTIONS.md`. Rules are `KZ1`–
`KZ10` and are cited by identifier alone.

---

## KZ1 — Scope: the system of work, not the subject matter

A Kaizen observation is about **how this project is worked on**. It covers exactly three
things:

1. **The governance instructions themselves** — absent, ambiguous, self-contradictory, or
   costing more than they return.
2. **The execution of those instructions** — a rule that was not followed, or could not be
   followed as written. A failure to execute `AGENTS.md` is a governance failure, and it
   counts on first occurrence; it does not have to recur, and no rule change need be proposed.
3. **The working environment** — the tooling, platform and filesystem the work runs on, where
   it fails or behaves differently than the governance assumes.

**The test, applied before you write the row:**

> *Is the defect in the instructions, in how they were executed, or in the environment?*
> *Or is it in the content of what we are producing?*

**A defect in the *content* of a project document is not Kaizen, however much it looks like
drift.** Two figures that disagree inside a plan, a spec that contradicts a decision about
what is being produced, a stale figure in a research doc — these belong in
`OPEN_QUESTIONS.md` (§3) or a standing decision (§9). Kaizen's subject is the instructions and
the environment, never the material they govern.

**`kaizen/` never holds a subject-matter position**, and `OPEN_QUESTIONS.md` never holds a
process complaint. Where an item genuinely has both faces, split it — the subject half is a
Q-row, the process half a K-row, and each names the other in its `Ref`.

### The registers, side by side

| Register | Subject | The question it answers |
|---|---|---|
| `log_book/` (§1) | events | *That* something happened, and which file to open. |
| `OPEN_QUESTIONS.md` (§3) | the subject matter | What is still undecided about **the work**. |
| `SETTLED.md` (§9) | constraints | What is no longer up for discussion. |
| `project_management/decisions/` (§9) | decisions | What was decided, and what it binds. |
| **`kaizen/KAIZEN.md` (§12)** | **the system of work** | Where **how we work** is failing us. |

## KZ2 — When you must raise one: the six trigger classes

Raise a K-row when the work hits one of these. Outside them, raising is permitted and
welcome but not required — a register that admits everything stops being read.

| Class | What it is | Gate |
|---|---|---|
| `recurrence` | The same problem has now occurred **twice or more**, whether or not each occurrence was individually fixed. | Second occurrence. |
| `race` | Concurrent agent work collided: an overwritten edit, a mid-file insertion, a lost write, the same identifier claimed twice, a file read stale and written back over someone else's change. | **First occurrence.** |
| `drift` | Two artifacts that are supposed to agree no longer do — a document against `AGENTS.md`, an index against its folder, a summary against the thing it summarises, a record against what it binds. | **First occurrence.** |
| `gap` | An instruction was **absent, ambiguous, or self-contradictory at the moment an agent needed it** — including a rule whose correct application was not obvious to the agent applying it. | **First occurrence.** |
| `burden` | A rule is producing rework, or is being followed partially, inconsistently, or at a cost out of proportion to what it returns (*muri*). | Second occurrence. |
| `environment` | The tooling, platform or filesystem the work runs on fails, or behaves differently than the governance assumes — a lock that cannot be cleared, a file that cannot be deleted, a clock that disagrees, a sync layer that reverts a write. | **First occurrence.** |

**Why the gates differ.** A race, a drift, a gap and an environment fault are each evidence of
a defect the first time they appear: they cannot be caused by an off day, only by something
the system does not specify or does not control. Recurrence and burden need a second data
point, because one instance of either is as likely to be circumstance as cause.

**Where more than one class fits, use the one that triggered the raise** and say so in the
row. The classes are not mutually exclusive — a platform fault seen for the third time is
both `environment` and `recurrence` — and re-classifying another agent's row later is churn,
not correction.

**The recurrence gate counts occurrences, not fixes.** A problem fixed silently three times is
a `recurrence` item on the second, and the fact that each was fixed is the observation, not
the defence.

## KZ3 — A suggestion carries no force

This is the load-bearing rule of the convention, and the one an agent is most likely to break
by accident.

A K-row may carry a suggested remedy. **That suggestion is not a rule, not a decision, and not
practice.** It has exactly the standing of a note someone left on the wall.

- **No agent may cite a K-row as authority for how to work.** If you find yourself writing
  "per K12…" as a reason for doing something, stop: either the change has landed in the
  standard, in which case cite the standard, or it has not, in which case there is nothing to
  cite.
- **Practice changes only when the change lands somewhere binding** — `AGENTS.md`, a folder
  `README.md`, a standing decision (§9), or a template. At that moment, and not before, the
  K-row moves to `actioned` and records where it landed (`KZ6`, `KZ7`).
- The Suggestion cell is **optional and may always be left empty.** "I do not know what would
  fix this" is a complete and useful K-row. An observation with no remedy is worth more than a
  remedy invented to fill a column.

**Why this rule is strict.** A register of unofficial fixes that agents begin to follow is a
second rulebook — unversioned, unreviewed, invisible to `AGENTS.md`. That is precisely the
drift Kaizen exists to catch, arriving through Kaizen's own front door.

## KZ4 — A row is a record, not an analysis

Same discipline as the §3 register and the §7 Version Tracking table, one notch tighter.

- **Hard ceiling ~1,200 characters per K-row**, of which the **Suggestion cell is ~300**.
- The row carries: what was observed, where (file, rule, sequence), and the evidence a reader
  can check. Not: root-cause analysis, alternatives, an impact map, or a design.
- Where an item genuinely needs working out, it gets **its own document in `kaizen/`** and the
  row points at it with a single link. **No K-row introduces its own sub-section under
  `## Open`; the table is the only structure there.**

**Test:** if the material would still make sense in the referenced document on its own, it
does not belong in the row.

## KZ5 — The subject is the system, never the agent

Write what the system permitted, not who did it. `log_book/` already records which agent
raised the item (`KZ8`), so provenance is not lost — it is kept where attribution belongs and
out of where analysis belongs.

Good: *"Two agents claimed the same Q-number in one session; nothing in §3 makes allocation
atomic."*

Bad: *"\<Agent A\> took a Q-number \<Agent B\> had already used."* Same facts, wrong subject,
and it names a participant rather than the missing rule.

This applies to the human owner as well as to agents. A K-row about an instruction that turned
out to be ambiguous describes the ambiguity, not its author.

## KZ6 — Row lifecycle: five states, no deletions

| Status | Meaning |
|---|---|
| `open` | Recorded; not yet dispositioned. |
| `watching` | Real, understood, and **deliberately not being acted on yet** — held to see whether it recurs or grows. |
| `actioned` | A change landed somewhere binding. The row **names where**, and stops there. |
| `accepted` | Deliberately not changing anything: the friction is the price of something worth more. The row **says what that something is**. |
| `void` | Not real after all — a misreading, or already covered by a rule the observer had not found. The row says which. |

**`watching` and `accepted` are the two states that make this register honest.** Without them,
every item is an implied obligation, agents stop raising things they cannot also solve, and
the register empties out. An item may sit in `watching` indefinitely; that is a disposition,
not a backlog.

**Rows are never deleted and never renumbered.** Unlike `log_book/`, a K-row's `Status` and
`Ref` cells *are* edited in place as it moves through its lifecycle — it is a register, like
`OPEN_QUESTIONS.md`, not an append-only log. The `Observation` cell, once written, is not
rewritten; a correction is appended to it.

## KZ7 — How an item leaves the register

| If the item turns out to be… | It leaves by… | Ending status |
|---|---|---|
| a missing, ambiguous or contradictory instruction | an edit to `AGENTS.md` or the owning folder `README.md` | `actioned` |
| a constraint the project should now be under | a **standing decision** (§9), which then lands in `SETTLED.md` | `actioned` |
| a pending decision that blocks or shapes the work | a **Q-row** in `OPEN_QUESTIONS.md` (§3), which the K-row then references | `actioned` |
| real, but not yet worth the cost of changing anything | nothing — kept and watched | `watching` |
| a cost worth paying | nothing — recorded with the reason | `accepted` |
| not a real defect | nothing | `void` |

**Kaizen is never itself the destination of a fix.** The register records that something was
wrong and points at where it was put right; it does not hold the correction.

## KZ8 — Every raise and every status change gets a log row

Per §1, using the `kaizen` category, with `file_affected` set to `kaizen/KAIZEN.md`. One row
when an item is raised, one when its status changes. The ~300-character `statement` ceiling
applies as everywhere else — the row says that K*n* was raised or moved and to what, and the
register holds the rest.

## KZ9 — Raising an item never blocks the work in hand

Record the observation and carry on with the task. Kaizen is an andon signal, not a stop-work
order: an agent that must choose between finishing its task and reporting friction will report
nothing, and the register will be empty exactly when the project is under the most pressure.

**The one exception is §2**, which is a different duty and unchanged by this: if the thing you
have noticed is that the action you are about to take conflicts with an established position
or is about to corrupt something, stop and surface it now. That is a §2 escalation, and it may
*also* deserve a K-row afterwards.

## KZ10 — The register is read, not just written

A register nobody revisits is a diary. Two cheap triggers, chosen because they occur naturally
rather than on a calendar nobody honours:

1. **Before editing `AGENTS.md`, a convention record, or a folder `README.md`**, read the
   `open` and `watching` rows and check whether the edit in hand should absorb any of them. An
   instruction being rewritten is the cheapest moment to fix an instruction already known to
   be wrong.
2. **When raising a new K-row**, scan the existing rows first. If the same observation is
   already there, do not add a second row — append the new occurrence to the existing one and,
   if it was `watching`, that is usually the evidence that moves it.

Trigger 2 is also how the `recurrence` class is enforced in practice: recurrence is only
visible to an agent that looked.

---

---

## Status of an analysis document

A `kaizen/` analysis document is a one-shot investigation of a single K-row, not a living
reference. Its `status` therefore moves — and **it moves with the K-row it serves**, in the
same edit, the way §6 and §7 are updated together.

The values are the §6 controlled vocabulary defined in `front_matter/README.md`. **This
section maps them onto this document class; it does not add to them.** Inventing a status
here would be precisely the drift Kaizen exists to catch.

| K-row status | Analysis doc `status` | What it means |
|---|---|---|
| `open`, `watching` | `draft` | The analysis is written, but nothing has been acted on. It proposes; it does not yet record. |
| `actioned` | `decided` | An option was taken and landed somewhere binding. The document now records what was applied. |
| `accepted` | `decided` | A deliberate decision to change nothing is still a decision, and the document records it. |
| `void` | `withdrawn` | The observation was not real, so the analysis never took effect. There is no successor — that is what distinguishes it from `superseded`. Say why at the top and leave the rest intact. |
| *(any)* | `superseded` | A later analysis of the same K-row replaces this one. Cross-link both in `related` per §6 and add `superseded` to `cssclasses`. |

**`active` is not used for an analysis document.** It belongs to the living documents in this
folder — `KAIZEN.md` and this README. An analysis that has not resolved is
`draft`, not `active`.

**`decided` requires an outcome section.** The status asserts that something was applied, so
the document has to show it: a final `##` section, placed before `## Version Tracking`,
recording **what was decided, by whom, on what date, what actually landed, and what was not
adopted and why.** A `decided` analysis with no outcome section is malformed, not merely thin.

**The recommendation is not the outcome.** Where the decision differed from what the analysis
recommended, or took only part of it, the outcome section records **what was applied**, not
what was proposed. The analysis sections stand as written: they were adopted or overruled, not
revised. Correct a stale framing sentence in the preamble rather than rewriting the argument.

## File conventions

- Markdown front matter per §6 and a `## Version Tracking` section per §7, as everywhere else.
- Files are UTF-8, no BOM, LF line endings (§8).
- **Kaizen is not a decision series.** §9 governs standing decisions and nothing here adds to
  them. This README is a convention document in the same family as `front_matter/README.md`,
  edited in place under §6 and §7 like any other `active` document.

## Version Tracking

| Version | Date | Author | Description |
|---------|------|--------|-------------|
| 1.0 | <YYYY-MM-DD> | <AGENT_NAME> | Scope and convention for the `kaizen/` folder: what a Kaizen observation is, rules `KZ1`–`KZ10` covering the six trigger classes, the non-binding-suggestion rule, the row lifecycle and exit routes, and the status lifecycle of an analysis document. |
