---
title: "<PROJECT_NAME> — Project Instructions"
aliases:
  - AGENTS
area: meta
type: instructions
status: active
version: "1.0"
created: <YYYY-MM-DD>
updated: <YYYY-MM-DD>
tags:
  - instructions
  - governance
  - conventions
  - decisions
related:
  - "[[CLAUDE]]"
  - "[[OPEN_QUESTIONS]]"
  - "[[SETTLED]]"
  - "[[log_book/README]]"
  - "[[front_matter/README]]"
  - "[[project_management/decisions/README]]"
  - "[[kaizen/README]]"
  - "[[kaizen/KAIZEN]]"
  - "[[OPTIONAL_MODULES]]"
description: "Governing project instructions, §1–§12: decision log, conflict surfacing, open questions, file placement, conservative estimation, front matter, Version Tracking, encoding, standing decisions, multi-agent conduct, optional modules, and the Kaizen register."
created_by: <AGENT_NAME>
---

# <PROJECT_NAME> — Project Instructions

These instructions govern how every agent works on the <PROJECT_NAME> project. They
override default behavior.

**This file is the single canonical source of truth.** Codex loads `AGENTS.md` directly;
Claude Code loads `CLAUDE.md`, a thin pointer back to this file; any chat-tool "project
instructions" field should point here rather than hold its own copy. Edit instructions
**only in this file**, so nothing can drift.

**This file states the rules; the folder `README.md` files hold the mechanics.** Each
section names the document that owns its full convention. That split is deliberate — this
file is loaded on every session by every agent, so it carries what must be *known*, not
what can be *looked up*. Keep it under 30 KB; Codex truncates silently above that.

<One paragraph: what this project is, who it is for, and what the deliverable is. An agent
reading only this file should understand the subject well enough to place a new document
sensibly.>

Timezone for all logs and timestamps: **<TIMEZONE>** (e.g. `America/Chicago (CST/CDT)`).
Always label which offset is in force.

**Section numbering is stable.** Other documents cite `AGENTS.md §N`. When you add a rule,
**append a new section at the end** rather than inserting one — renumbering silently
invalidates every existing citation, including those inside dated snapshots that must not
be rewritten. Discoverability comes from cross-references, not adjacency.

---

## 1. Decision log (`log_book/`)

Maintain an append-only decision log under `log_book/`: **one CSV per day**,
`YYYY-MM-DD.csv` (project timezone), columns
`timestamp,agent,category,file_affected,statement`, header row in every file.

- **Append only, at the physical end of the file** — never after your own most recent row.
  Another agent may have written since you last looked, and the file's physical order *is*
  the chronological order. Never rewrite or delete a prior row; a correction is a new row
  that references what changed.
- Write a row per **meaningful decision** — one made, a fix applied, an analysis concluded,
  a question raised or resolved, a policy call, a structural choice. **Do not log** routine
  reads and writes, minor edits, or mechanical steps.
- `category` is a **closed vocabulary**: `decision`, `fix`, `analysis`, `question`,
  `resolved`, `research`, `admin`, `kaizen`. Propose additions in `log_book/README.md`
  before use.
- `agent` uses your canonical name from the roster in `front_matter/README.md`.
- **`statement` has a hard ceiling of ~300 characters.** The log is an *index* of
  decisions, not a record of them: a row says that a decision happened, who made it, and
  which file to open. **Test:** if the detail would still make sense inside the
  `file_affected` document, it belongs there, not in the row.
- Log entries as decisions happen, not in a batch at the end.

The schema, the appending procedure that prevents multi-agent mid-file insertions, the
worked good/bad pair, the recorded exceptions to append-only, and the line between silent
format maintenance and a documented exception are in **`log_book/README.md`**.

The log records *that* a decision happened and points at the file. Where the decision
itself is written down, and what force it carries, is **§9**.

## 2. Don't be a yes-man

Do not simply agree. When a request, claim, or proposed step is out of place, ambiguous, or
contrary to an established fact or prior decision, **stop, surface the conflict explicitly,
and ask for confirmation** before proceeding. State what the established position is, what
the new input implies, and why they conflict. Being right and clear is more valuable than
being agreeable.

This is not licence to be contrarian. The obligation is to name a *real* conflict with a
*named* prior position — not to manufacture objections.

## 3. Track open questions like a project manager

Open questions must never be silently dropped. `OPEN_QUESTIONS.md` at the project root is
the live register of pending definitions, decisions, and unknowns. It is the only place
that shows all pending work, so nothing may keep a private one — a standing decision in
particular never carries an open-questions table (**§9**).

**Its subject is the work** — what is undecided about *what we are producing*. Pending
observations about *how we produce it* belong to the Kaizen register (**§12**), which is
the one sibling to this rule. Where an item has both faces, split it: the subject half is a
Q-row, the process half a K-row, and each names the other.

`OPEN_QUESTIONS.md` is the **broadening** pole; `SETTLED.md` (§9) is the **narrowing** one.
Neither works without the other.

- Record a question the moment it arises, with the date raised and what it blocks, and log
  a `question` row.
- Proactively resurface unresolved questions when they become relevant, and flag when a
  pending item is holding up progress. When one closes, move it to `## Closed` and log a
  `resolved` row.
- **A question closes in one of four ways**, named in the `Disposition` column: `answered`
  (someone decided it), `moot` (a standing decision closed off the fork, so it is no longer
  askable), `superseded` (it was answered, and a later decision overturned that answer), or
  `withdrawn` (it stopped mattering). **Do not record a mooted question as answered** — the
  next reader will hunt for an answer that was never given.
- **A closed row is not frozen.** `superseded` is applied to a row already in `## Closed`
  by a decision that arrives later (§9.4). The original decision text stays intact with a
  supersession note prepended and the record named in `Ref`. Rows are never deleted.
- **Open rows carry a `Constrained by` column** naming the standing-decision constraints
  that already bound the question (§9). A question sitting inside three constraints is much
  smaller than it looks — that is the mechanism working.
- **When a standing decision is accepted, reconciling this register is blocking** (§9.4).
- **Register, not analysis.** A Q-row carries the question, the decision needed, and what
  it touches. **Hard ceiling ~2,000 characters.** Rationale, alternatives, impact maps and
  recommendations live in a referenced research or spec doc; the row links to it.
  **Test:** if the material would still make sense in the referenced doc on its own, it
  does not belong in the register. The same applies to the `## Closed` table — closed
  questions are records, not analyses.
- **No Q-row introduces its own sub-section under `## Open`;** the table is the only
  structure there. Where a row needs a pointer to its analysis, it goes under
  `## Pointers to supporting analysis`, which is a pointer — naming the doc and what lives
  there — not a summary of it.

Table schemas, the disposition definitions, and the supersession notation are in
**`OPEN_QUESTIONS.md`** itself.

## 4. File placement discipline

Keep the workspace organized. Every folder listed in `README.md` has a `README.md` of its
own; root holds top-level project docs only.

**Standing decisions** live in `project_management/decisions/` as `SD-<NNN>_<slug>.md`,
and the constraints they set are indexed in `SETTLED.md` at the root. Their governance is
**§9**, not this section.

When creating a file with **no clearly established home**, propose where it should live and
why — **and ask before assuming.** Do not scatter files at the root by default.

**Every new folder gets a `README.md`** saying why it exists, what belongs in it and what
does not, and any naming conventions it follows. Create it when you create the folder.

## 5. Conservative estimation

Be conservative in all estimates — effort, timelines, budgets, viability. Prefer ranges
with stated assumptions over single optimistic numbers, and surface downside cases. Do not
overstate readiness or understate cost. Flag anything that depends on an unresolved open
question, and name the question.

## 6. Markdown front matter

Every Markdown file carries YAML front matter per **`front_matter/README.md`**, which owns
the full standard: field definitions, the controlled vocabularies for `area` / `type` /
`status`, the agent roster, authorship tracking, and the migration policy. Copy
`front_matter/_template.md` to start a new file.

Required: `title`, `area`, `type`, `status`, `version`, `created`, `updated`, `tags`,
`related`, `description`, `created_by`. On a material change, update `updated` and bump
`version` — **minor** within existing scope, **major** when scope, conclusion, or structure
changes substantively. When one document supersedes another, set the old one's
`status: superseded` and cross-link them.

**The schema is Obsidian-compatible, and four formatting rules keep it that way.** Getting
these wrong does not break the file — it silently degrades it, which is worse:

- **Dates are unquoted** (`updated: 2026-07-15`). Quoted, Obsidian types them as Text and
  every date sort, filter and summary stops working.
- **`version` is always quoted.** The inverse rule, for a concrete reason: unquoted, YAML
  reads `1.10` as `1.1` and it collides with version `1.1`. Do not "fix" this one while
  applying the rule above.
- **Lists are block style** (`- value` per line) — what Obsidian writes back the moment
  anyone edits a property in the app. Flow style produces reformatting churn that hides the
  real change.
- **`related` holds quoted vault-relative wikilinks** without the `.md`. Plain path strings
  are invisible to the link graph, the backlinks pane, and `file.hasLink()` queries.

Property values are plain text — **no markdown, no nesting.** Obsidian renders neither.

**Everyone who touches a document is named.** Set `created_by` on creation (read-only
thereafter) and append yourself to `reviewed_by` on each material edit (FIFO, no
duplicates). Humans and agents draw from the same roster.

**`description` is pure description, not history** — one sentence (≤ ~200 chars) stating
what the document **currently is**. Never version deltas or review history; that belongs in
Version Tracking (§7). Rewrite it in the same edit that bumps `version` and `updated`.

Front matter is half a document's metadata; the body-level history is **§7**. Both halves
are updated in the *same* edit.

## 7. Version Tracking section

The companion to §6: front matter says *which* version a document is at, the body-level
`## Version Tracking` table says *what changed* in each. Never update one without the
other. Full convention in **`front_matter/README.md`**.

**Which documents carry it.** Any document likely to be materially revised more than once —
in practice every `active` / `draft` / `decided` document. It is the **last** `##` in the
body. Columns: `Version` (mirrors front matter), `Date` (`YYYY-MM-DD`, the release date,
may repeat across rows), `Author` (a single name from the roster — whoever wrote the
change, even if someone else created the document), `Description`.

**Scope of a Description — the subject is always *this document*.** A row answers one
question: what changed inside this file? Not a session summary, not a research digest, not
a cross-file changelog. **The test:** read each sentence and ask whether it would still be
true had you never opened this document. If yes, it belongs elsewhere.

Three things are **not** changes to this document and must not appear: **the findings of a
doc you referenced** (updating a pointer changes one line here; that doc's conclusions are
its own content), **edits to other files in the same session** (five files touched means
five rows in five documents — the cross-file narrative is `log_book/`), and **front matter
bookkeeping** (the table already shows version and date; an unchanged field is not a
change — mention front matter only for something meaningful like `status: superseded`).

**Length follows scope:** 150–400 characters is normal. The 2,000 cap is a ceiling for
genuinely large structural changes, not a target; re-read anything past ~600 against the
test above.

Rows are append-only, ascending, newest at the bottom — appended after the **last existing
row**, not after your own. A correction is a new row.

**If you materially edit a Markdown file with no Version Tracking section, add one in that
same edit** — not optional, not deferred. Move any history that accumulated in
`description` into it. Unreconstructable earlier history is one summarising row or omitted.
The only thing ruled out is a **bulk backfill pass** over files you were not otherwise
editing.

**Exclusions — `AGENTS.md` and `CLAUDE.md`** are exempt, because they load on every session
and a per-version table would bloat the context. Their history lives in `log_book/` and
version control; their front matter `version` / `updated` are **still maintained**. Future
always-loaded governance docs inherit the exemption by analogy.

## 8. File encoding & line endings

**Every text file is UTF-8, no BOM, LF line endings** — `.md`, `.csv`, source alike. Each
part prevents a specific recurring failure: a stray **Windows-1252** byte (em dash `—` as
`0x97`, curly quotes `0x91`–`0x94`) makes a file fail strict decoding and throws in any CSV
or YAML parser; a **BOM** makes a naive parser read the first line as `<U+FEFF>---`, so the
document appears to have no front matter at all, invisibly; **mixed line endings** turn a
three-line edit into a thousand-line diff.

**When rewriting files programmatically, open them in binary mode** — or pass `newline=''`
in Python. Default text mode silently converts line endings on write, turning a small path
rewrite into thousands of lines of diff noise. The content survives; the review does not.

**Verify before you commit, not after.** For any bulk edit, check that byte length and the
sorted multiset of lines changed only as intended. A mechanical edit that alters more than
you can account for is a defect regardless of whether the content survived.

## 9. Standing decisions (`SD`)

The third leg of decision governance, alongside §1 (the log — *that* a decision happened)
and §3 (the register — what is still *pending*). Those two **broaden**. This one
**narrows.**

A **standing decision** states what is settled. It removes options from the table, current
work must align to it, and it stays in force until a later standing decision revokes it.
Records live in `project_management/decisions/` as `SD-<NNN>_<short-slug>.md`, one numbered
series, each carrying a `class` — `substance`, `policy`, `delivery`, or `process`. One
series, because a delivery call narrows exactly as a substantive one does and "what is
settled?" should be one lookup.

### 9.1 Reading the settled state — before you propose anything

`SETTLED.md` is the live ledger of every constraint in force: one line each, pointing at
the record that set it. **Read it at the start of a session, and again before proposing any
course of action.**

- **A proposal that conflicts with an active constraint is not a proposal.** §2 applies:
  name the constraint, state what your input implies, and ask. Do not route around it
  silently, and do not present a ruled-out option as though it were still open.
- **Constraints apply together.** The settled state is the *combination* of every active
  row, not the newest record alone. Two active constraints that genuinely conflict are a
  defect — raise it and stop, rather than picking one.
- **Where work is out of alignment, closing that gap comes first.** The ledger marks these
  `drifting`; new work in a drifting area compounds it.
- **The ledger is an index, not a source of truth.** Where a row and its record disagree,
  the **record** is authoritative and the row is corrected.

An agent should not have to open twelve records and merge them mentally to learn what it
may propose. If that merging is happening, the ledger has stopped being maintained.

### 9.2 When to write one

When the decision **removes options from the table** — it is expensive to reverse,
constrains future work, or is one someone will reasonably ask "why?" about in six months.
Not for a reversible detail, or for something an existing document already settles. The
test is not "was this important?" but **"does work now have to align to this?"** If nothing
downstream must change or stay in bounds, it is a `log_book/` row.

### 9.3 Force, and how it ends

**An accepted standing decision is binding and supersedes prior positions on its subject
wherever they live** — a spec, a policy draft, a published clause, a closed
`OPEN_QUESTIONS.md` row — named or not. Where another document conflicts, the standing
decision is what was decided and the other document is out of date until corrected.

**It can be changed or revoked only by a later standing decision that names it.** An
accepted record is never edited to say something different and never deleted; the
superseded record gets `Status: Superseded`, its **Superseded by** filled, and front matter
`status: superseded`. Permitted edits are typo fixes, broken links, status metadata, and
appended **later findings** (§9.6) — each a Version Tracking row, not a rewrite.

**Every record names what it rules out and what it displaces** — two tables that are the
point of the artifact, not paperwork attached to it. *What this rules out* is the narrowing
made legible to someone who was not in the room; *what this supersedes* names the documents
still saying something else, making the gap between decided and rewritten visible.

### 9.4 Accepting one is not complete until the register is reconciled

**Blocking**: a standing decision is not accepted until this is done, in the same session.
Walk **both tables** in `OPEN_QUESTIONS.md` — `## Open` *and* `## Closed`:

| The decision… | Do this |
|---|---|
| **answers** an open question | Move to `## Closed`, disposition `answered`, citing the constraint. |
| makes an open question **unaskable** | Move to `## Closed`, disposition `moot`. It was not answered; it stopped being a question. Recording it as `answered` is a lie the next reader will act on. |
| **narrows** an open question | Rewrite the row to the *residual* question and fill `Constrained by`. |
| **reverses a question already closed** | Set disposition `superseded`, prepend a note — *"**Superseded by SD-00N D\<n\> (date):** what changed"* — and add the record to `Ref`. Never edit the original text. |
| **raises** a new question | Add a Q-row pointing at the record (§3). |

**The `Closed` half is the one that gets skipped**, because a closed question feels
finished. A decision overturning an earlier answer leaves the register asserting something
untrue, read as current by anyone who does not open the record that reversed it.

Then add the new constraints to `SETTLED.md`, and anything ruled out to its "Ruled out"
table. A deferred sweep is how a register accumulates questions contradicting what is
already settled — and the next agent will work on them in good faith.

### 9.5 What a standing decision does not do

It replaces nothing else in this file; where they appear to overlap, this file governs:

| Concern | Stays with |
|---|---|
| That a decision happened, and where to read it | `log_book/` — §1 |
| What is still pending | `OPEN_QUESTIONS.md` — §3 |
| What is currently in force, at a glance | `SETTLED.md` — §9.1 |
| The analysis behind the decision | `research/` |
| How the decided thing actually works | the domain doc |

In particular, **a standing decision never carries its own open-questions table.**
Unresolved items are Q-rows pointing at the record (§3). A record may be accepted while
items remain open — usually will be — and may state what it explicitly defers; the
*tracking* of that deferral belongs to the register.

### 9.6 Later findings — what arrived after ratification

A record often attracts facts *after* it is accepted: a caveat discovered in use, a
constraint that turned out to bite differently, a question raised so often it deserves an
answer in the record itself. These have nowhere good to go. Re-deciding is disproportionate;
`research/` is where analysis lives, not caveats; and leaving them unwritten means the same
question is asked and re-answered every few months.

**A record may carry an optional `## Later findings` section**: dated, append-only entries
recording something discovered after acceptance whose only sensible home is the record.

> **YYYY-MM-DD —** What was found, and what it means for a reader of this record.

**A finding records what was discovered. It never restates, qualifies, narrows, or extends
a numbered `D`.** If the note changes what a `D` means, what it requires, or who it binds,
stop — that is a **new standing decision**, not a finding. **A finding that fails that test
is not trimmed until it passes; it is written up as the decision it actually is.** The
section is deliberately narrow because an appendable block is the obvious route by which
decision revision re-enters a series built to forbid it (§9.3).

The section is **omitted until there is one** and never carried empty. Each appended
finding takes a Version Tracking row (§7) and a `log_book/` row (§1). Analysis still goes
to `research/`, pending items to `OPEN_QUESTIONS.md` (§3), mechanics to the domain doc.

**Writing one.** Start from `project_management/decisions/_SD_template.md`. Conventions and
the index are in `project_management/decisions/README.md`; the rules are
`SD-000_standing-decisions-convention.md` (`G1`–`G9`), which this section summarises. Every
record also gets a `decision` row in the day's log (§1) and a row in the folder index.

## 10. Working alongside other agents

This governance works with one assistant and is *designed* for several.

- **Read before you write.** Re-read `SETTLED.md`, `OPEN_QUESTIONS.md`, the day's
  `log_book/` CSV, and the Version Tracking table of any file you are about to edit. Stale
  context is the root cause of every append-order defect this governance exists to prevent.
- **Append at the file's actual end, never after your own last entry.** Stated in §1 for
  the log and §7 for Version Tracking; same rule, same failure mode.
- **Identify yourself consistently** — your roster name in the `agent` column,
  `created_by`, `reviewed_by`, and the Version Tracking `Author`. Add a new agent to the
  roster (and log it) before using its name.
- **Don't silently reverse another agent's decision.** §2 applies: surface the conflict,
  name the record, get confirmation. If it stands, it becomes a new standing decision
  naming the one it replaces (§9) — not an edit to the old one.
- **Leave the trail, not the conclusion.** A session ending without its `log_book/` rows
  and register updates is a session the next agent cannot reconstruct.

## 11. Optional modules

Domain-specific conduct rules — engineering posture, marketing-team simulation, research
standards and similar — are **not** part of this core file. They live in
`OPTIONAL_MODULES.md` as drop-in sections. Copy the ones this project needs in as appended
sections (§13 onward, per the stable-numbering rule), then delete `OPTIONAL_MODULES.md`. Do
not leave a module referenced but uncopied: an agent follows this file, not a menu.

## 12. Kaizen — the register of how we work (`kaizen/`)

Every other section governs the work. **This one governs the governing.**

`kaizen/KAIZEN.md` registers observations about **the system of work**: problems that
recur, agent writes that collide, documents that drift apart, instructions missing or
ambiguous when an agent reaches for them, rules costing more than they return. A
long-running project with written governance produces these reliably, and no other register
has a place for them — so they are handled as one-offs and the pattern never becomes
visible.

**The test, before you write anywhere:**

> *Is this about the thing we are working on, or about how we are working on it?*

| Register | Subject | Question |
|---|---|---|
| `log_book/` (§1) | events | *That* something happened. |
| `OPEN_QUESTIONS.md` (§3) | the subject matter | What is undecided about **the work**. |
| `SETTLED.md` + `decisions/` (§9) | constraints | What is settled, and what it rules out. |
| `kaizen/KAIZEN.md` (§12) | **the system of work** | Where **how we work** is failing us. |

**Scope is exactly three things:** the **governance instructions**, the **execution** of
them (a rule not followed, or unfollowable as written), and the **working environment**
(tooling, platform, filesystem). **A defect in the content of a project document is a
Q-row, however much it looks like drift.**

**Raise a K-row on one of six classes** — `race`, `drift`, `gap`, `environment`
(each counts on first occurrence), `recurrence` or `burden` (each needs a second). Outside
these, raising is welcome but not required.

**Three rules, all easy to break by accident:**

- **A suggestion in the register carries no force.** The Suggestion column is non-binding
  and **no agent may cite a K-row as authority.** Practice changes only when a change lands
  in this file, a folder `README.md`, a standing decision, or a template — at which point
  the row moves to `actioned` and names where it landed. A register of unofficial fixes
  agents begin to follow is a second, unversioned rulebook: the exact drift Kaizen exists
  to catch, arriving through its own front door.
- **There is no obligation to solve.** `watching` and `accepted` are proper dispositions,
  not backlog. A remedy invented to fill a column is worth less than the blank.
- **Raising never blocks the work in hand.** Record it and carry on. The one exception is
  **§2** — if what you noticed is that you are about to act against an established position,
  stop and surface it now, and open the K-row afterwards.

**The subject is always the system, never the agent.** A race is a property of the write
protocol; a rule producing divergent behaviour is an under-specified rule. Naming who did
it records the wrong subject and teaches nothing.

**Mechanics.** Rows are `K1`, `K2`, …, capped at ~1,200 characters (~300 for Suggestion) —
analysis goes to its own document in `kaizen/` and the row links to it. Rows are never
deleted or renumbered; `Status` and `Ref` are edited in place, the `Observation` is not.
Every raise and status change gets a `kaizen` row in the day's log (§1). **Before editing
this file, a convention record, or a folder `README.md`, read the `open` and `watching`
rows** — an instruction being rewritten is the cheapest moment to fix one already known to
be wrong.

The full convention, exit routes, and five-state lifecycle are in **`kaizen/README.md`**
(`KZ1`–`KZ10`), which this section summarises.
