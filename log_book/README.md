---
title: "log_book — append-only decision log"
area: meta
type: readme
status: active
version: "1.0"
created: <YYYY-MM-DD>
updated: <YYYY-MM-DD>
tags:
  - logging
  - conventions
  - index
related:
  - "[[AGENTS]]"
description: "Schema and rules for the append-only daily decision log: five-column CSV, the eight-value closed category vocabulary, the appending procedure, and the ~300-character statement ceiling."
created_by: <AGENT_NAME>
---

# log_book — append-only decision log

A chronological record of meaningful project decisions. Governed by `../AGENTS.md` §1.

## Rules

- **One file per day:** `YYYY-MM-DD.csv`, dated in the project timezone (`<TIMEZONE>`).
- **Append only — always at the physical end of the file.** Never edit or delete
  existing rows; a correction is a new row. **"Append" means after the very last line
  of the file, regardless of which agent wrote it.** Do NOT locate your own previous
  row in the file and insert after it — another agent may have added rows after yours
  since you last looked, and your new rows belong at the actual end of the file, not
  in the middle. The CSV is read top-to-bottom as a strict chronological log; the
  file's physical row order IS the chronological order, and that is the whole point of
  the format. See "Anti-pattern" below for the failure mode this rule prevents.
- Log **meaningful decisions** only — decisions, fixes, concluded analyses, questions
  raised/resolved, policy calls, structural choices. **Not** routine file operations or
  minor details.
- Log entries as they happen during a session, not in a batch afterward.

## Appending procedure

1. Read the file and identify the **very last non-empty line**, regardless of which
   agent wrote it or which timestamp it carries.
2. Add your new row(s) immediately after that last line.
3. If you find that another agent has written rows after your own most recent entry,
   that is expected and correct — multiple agents routinely work on the same day, and
   the file's physical order is the chronological order of writes, not the per-agent
   "last entry" of any one of them. Append at the file's actual end, not after your
   own previous row.

## Anti-pattern (do NOT do this)

The failure this rule exists to prevent, drawn from a real multi-agent day:

```
... earlier Codex entries at 15:55
WRONG INSERTION POINT ← Codex 20:03 entries inserted here, after Codex's own 15:55
Claude 19:32 entries (already in the file, below Codex's 15:55) ← now physically AFTER 20:03
Claude 21:02 entries appended at the actual end by Claude
Codex 20:06, 20:18 appended at the actual end by Codex (correct)
```

The four 20:03 rows ended up *above* the two 19:32 rows because the agent located its own
previous row (15:55) and inserted after it, instead of appending at the file's actual end.
The timestamp column still told the truth (20:03 > 19:32), but the file's physical order
was no longer chronological for those six rows — and the physical order is the contract.

**The fix is the procedure above: read the file fresh, find the last line of any agent,
and append after it.**

## Schema

Every file starts with this header row:

```
timestamp,agent,category,file_affected,statement
```

| Field | Meaning |
|-------|---------|
| `timestamp` | `YYYY-MM-DD HH:MM TZ` in the project timezone, e.g. `2026-07-15 09:56 CDT`. |
| `agent` | Which assistant or person made the entry, e.g. `Claude`, `Codex`, `<OWNER_NAME>`. Names come from the roster in `../front_matter/README.md`. |
| `category` | One of: `decision`, `fix`, `analysis`, `question`, `resolved`, `research`, `admin`, `kaizen`. **Closed vocabulary** — do not invent values; propose an addition here (and log it) first. Projects with a distinct domain may add one or two (e.g. `marketing`, `arch`, `infra`) — add them to this table when you do. |
| `file_affected` | File created/updated, if any; otherwise empty. |
| `statement` | Single-line summary of what's worth logging. **Hard ceiling ~300 characters** — see "Statement length" below. Wrap in double quotes if it contains a comma. |

**`kaizen`** — a row in `kaizen/KAIZEN.md` was raised, or an existing one changed status
(`AGENTS.md` §12). `file_affected` is `kaizen/KAIZEN.md`; the statement names the K-number and
what moved, and the register holds the rest. It is deliberately distinct from `question`: a
`question` row tracks something undecided about **the work**, a `kaizen` row an observation
about **how the project is worked on**.

Files are **UTF-8, no BOM, LF line endings** (`AGENTS.md` §8). Watch for Windows-1252
characters (em dash `—` as `0x97`, curly quotes as `0x91`–`0x94`) leaking in from
copy-paste; they make the file fail strict UTF-8 decoding and break CSV tooling.

If a statement contains a double quote, escape it CSV-style by doubling it: `""like this""`
inside an already-quoted field.

## Statement length

**Hard ceiling: ~300 characters. One or two sentences.**

The log is an **index** of decisions, not a record of them. A row's job is to tell a
reader that a decision happened, when, who made it, and **which file to open**. The
reasoning, the alternatives considered, the precedent, the implementation detail —
all of it lives in the document named in `file_affected`.

**Test:** if the detail would still make sense inside the `file_affected` document,
it belongs there, not in the log row. A row that reads like a changelog entry has
already overrun; a row that restates a document's Version Tracking description is
duplicating it.

This mirrors the discipline applied elsewhere: `AGENTS.md` §3 caps `OPEN_QUESTIONS.md`
Q-rows at ~2,000 characters, and §7 caps Version Tracking descriptions at 2,000. The
`statement` field is the **shortest** of the three, and its ceiling is an order of
magnitude tighter for that reason.

### Good / bad

Good — 168 characters, names the change and points at the file:

```
2026-07-24 14:18 CDT,Claude,decision,AGENTS.md,"Promoted Version Tracking out of §6 into its own §7; §6 heading mislabelled a body-level section and carried three distinct rules."
```

Bad — same decision, 548 characters. The rationale, the precedent, the cross-reference
mechanics and the `description` rewrite all belong in `AGENTS.md` itself:

```
...,"Promoted Version Tracking out of §6 Markdown front matter into its own §7 Version Tracking section (v1.11→v1.12); heading was mislabelled (VT is a body section, not YAML) and §6 carried three distinct rules. Mirrors front_matter/README.md, where Fields and Version Tracking are already sibling ## sections. Added bidirectional cross-references so the coupled edit (bump version + updated + rewrite description + append VT row) stays explicit; rewrote the AGENTS.md front matter description accordingly. AGENTS.md/CLAUDE.md exclusion moved intact into §7."
```

### Why a number, not a phrase

A qualitative rule ("keep it brief", "no deep detail") does not survive contact with
several agents. Measured across 555 rows of a real multi-agent log written under exactly
that phrasing, the result was a median of 290 characters, a mean of 492, a p90 of 1,094
and a max of 3,244 — with 35% of rows over 500, per-agent medians diverging 3× and maxima
8× under the *same* instruction. The ~300 ceiling is set at the observed median and at the
practice of the most disciplined agent. Set a number, or the field grows.

## Exceptions to append-only

Append-only is the rule; a genuine exception is rare and is **recorded here** as a
blockquote note when it happens, naming the date, the reason, what changed, and where the
pre-change snapshot lives. Legitimate examples: a one-time backfill when a column is added
to the schema, a stable re-sort after an interleaving defect, a row split or merge, a
character substitution that changes text. An exception that is not documented here is
indistinguishable from a violation.

### Format maintenance is not an exception

The notes above record repairs that **changed what a row says or where it sits**. Those are
departures from append-only and they earn a blockquote, a `log_book/` row, and a Version
Tracking row on this file.

**Format-only maintenance is not in that class and gets none of it.** Where <OWNER_NAME>
asks for a purely technical repair — line-ending normalisation, a stray BOM, trailing
whitespace, re-encoding that preserves every character — just do it. **No blockquote, no
`log_book/` row, no Version Tracking row, no `.bak`.** The log records decisions; a line
ending is not one, and ceremony spent on it dilutes the exception notes that matter.

**The test — does the change alter any statement's text, or any row's position?**

| | Content or order changed? | Treatment |
|---|---|---|
| Line endings, BOM, trailing whitespace, lossless re-encoding | No | Silent maintenance. Do it and move on. |
| Character substitution, row split/merge, re-sort, backfill, added column | Yes | Documented exception: blockquote above, `log_book/` row, VT row, snapshot. |

Two conditions, both required, for the silent path: **<OWNER_NAME> asked for it**, and it is
**provably lossless** — verify byte-level that the only bytes changed are the ones you
intended (`AGENTS.md` §8), and if you cannot show that, it is not maintenance.

An agent does not decide on its own to normalise the log. Noticing a defect is worth
raising; repairing it unasked is not.

Keep a `.bak` of the pre-change file alongside it for rollback.

## Example

```
timestamp,agent,category,file_affected,statement
2026-07-15 10:10 CDT,Claude,question,OPEN_QUESTIONS.md,"Raised Q01: which of the three candidate scopes is in for the first milestone? Blocks the plan and the budget."
2026-07-15 14:02 CDT,Codex,decision,project_management/decisions/SD-001_vendor-selection.md,"SD-001 accepted: vendor B settled. Rules out vendor A and multi-year terms."
2026-07-15 14:05 CDT,Codex,resolved,OPEN_QUESTIONS.md,"SD-001 register sweep: Q02 answered, Q03 mooted, Q04 narrowed to the tier question, Q05 raised."
```

Note the last two rows: a standing decision and the register sweep that completes it are
separate entries, written minutes apart as each happened (`AGENTS.md` §9.4).

A longer worked day ships as `YYYY-MM-DD.csv.example` in this folder — delete it when the
real log starts.

## Version Tracking

| Version | Date | Author | Description |
|---------|------|--------|-------------|
| 1.0 | <YYYY-MM-DD> | <AGENT_NAME> | Schema and rules for the append-only daily decision log: five-column CSV one file per day, closed category vocabulary, the appending procedure that prevents multi-agent mid-file insertions, and the ~300-character statement ceiling. |
