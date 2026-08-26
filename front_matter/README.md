---
title: "front_matter/ — Markdown front matter standard"
area: meta
type: reference
status: active
version: "1.0"
created: <YYYY-MM-DD>
updated: <YYYY-MM-DD>
tags:
  - conventions
  - obsidian
  - reference
related:
  - "[[AGENTS]]"
  - "[[front_matter/_template]]"
description: "The Markdown front matter standard: an Obsidian-compatible property schema, controlled vocabularies, the agent roster, authorship tracking, the Version Tracking section, and the migration policy."
created_by: <AGENT_NAME>
---

# front_matter/ — Markdown front matter standard

## Purpose

This folder defines the **YAML front matter standard** for every Markdown file in the
<PROJECT_NAME> project. Front matter is the small metadata block at the very top of a `.md`
file, fenced by `---`. Its job here is practical: make it cheap to **find, filter, and
link** the right document without opening it. A reader — human or agent — should be able to
scan `area`, `type`, `tags`, and `description` and know what a file is and whether it's
relevant, then follow `related` to neighbors, all without paying the cost of reading full
documents.

Governed by `AGENTS.md` §6 (fields, `description` discipline, authorship tracking) and
`AGENTS.md` §7 (the body-level Version Tracking section). This standard is the source of
truth for both; `_template.md` is a copy-paste starting point.

**The schema is Obsidian-compatible by design.** Every property name and value form below is
chosen so the vault opens in [Obsidian](https://obsidian.md) with correct property types, a
live link graph, and working [Bases](https://help.obsidian.md/bases) queries — with no
mapping layer. The rules that exist *specifically* for that reason are marked
**[Obsidian]** so you know what you'd be giving up if you break one.

## Where it goes

The block is the **first thing in the file**, before the `# Title`:

```markdown
---
title: "<PROJECT_NAME> — Vendor comparison"
area: research
type: research
status: active
version: "1.0"
created: 2026-07-15
updated: 2026-07-15
tags:
  - vendor
  - budget
related:
  - "[[OPEN_QUESTIONS]]"
  - "[[SD-001]]"
description: "Scores three candidate vendors on cost, lock-in, support and exit path, and recommends one."
created_by: Claude
---

# <PROJECT_NAME> — Vendor comparison
...

## Version Tracking

| Version | Date | Author | Description |
|---------|------|--------|-------------|
| 1.0 | 2026-07-15 | Claude | Initial comparison of the three candidates against the Q02 criteria. |
```

## Fields

Written in the order below. Obsidian preserves property order as authored, so a consistent
order makes every file scannable in the same shape.

| Field | Required | Obsidian type | Meaning |
|-------|----------|---------------|---------|
| `title` | yes | Text | Human title. Mirrors the document's `# H1`. Quote it — titles routinely contain a colon. |
| `aliases` | on decision records | Aliases | Short citable IDs for this document. **[Obsidian]** a default property: `[[SD-001]]` resolves to `SD-001_vendor-selection.md` only because the alias exists. See "Aliases" below. |
| `area` | yes | Text | Primary domain. **Controlled vocabulary** (below). Usually the top-level folder. |
| `type` | yes | Text | Kind of document. **Controlled vocabulary** (below). |
| `status` | yes | Text | Lifecycle state. **Controlled vocabulary** (below). |
| `class` | on standing decisions | Text | What kind of decision this settles — `substance`, `policy`, `delivery`, `process`. Used only on `type: decision-record`; see `AGENTS.md` §9. |
| `version` | yes | Text | `major.minor` string — **always quoted**, see "Why `version` is quoted" below. **Minor bump** (`1.11` → `1.12`) for a material revision within the document's existing scope. **Major bump** (`1.x` → `2.0`) when scope, conclusion, or structure changes substantively. Minor numbers are not capped at 9. |
| `created` | yes | Date | `YYYY-MM-DD` the document was created. **Set once, never edited.** Unquoted. |
| `updated` | yes | Date | `YYYY-MM-DD` the content was last materially changed. Unquoted. |
| `tags` | yes | Tags | Keywords for search and filtering. Block list. **[Obsidian]** a default property; tags may not contain spaces — use hyphens. |
| `related` | yes | List (of Links) | Wikilinks to closely related docs. **Kept light** — 1–4 obvious neighbors, not an exhaustive backlink graph. `[]` if none. See "The `related` field" below. |
| `description` | yes | Text | One sentence (≤ ~200 chars): what the doc **currently is**, in its latest version, so it can be understood without opening it. **Pure description — never history.** No version deltas, no "v1.x added Y" — those belong in Version Tracking. Rewrite it on every material revision, in the same edit that bumps `version` and `updated`. **[Obsidian]** this is Obsidian Publish's reserved property for exactly this content. |
| `created_by` | yes | Text | Who created the document — an agent or a person, from the roster below. **Read-only once set.** |
| `reviewed_by` | when edited by someone else | List | Ordered list (FIFO) of who has materially edited the document after creation. Append-only, no duplicates. **Omit the field entirely** if nobody has edited it since creation. |
| `cssclasses` | optional | List | **[Obsidian]** a default property; lets a CSS snippet style individual notes. Recommended use: add `superseded` when `status` flips, so retired documents are visually obvious. |

### Value formatting rules

These are small and they matter. Each one prevents a specific failure:

- **Dates are unquoted.** `updated: 2026-07-15`, never `updated: "2026-07-15"`.
  **[Obsidian]** quoting makes it a Text property — the date picker disappears, sorting
  becomes lexicographic by accident, and every date filter and `Earliest`/`Latest` summary
  silently returns nothing.
- **`version` is always quoted.** The inverse of the rule above, for a concrete reason:
  unquoted, YAML parses `1.10` as the number `1.1`, which collides with version `1.1` and
  destroys the minor sequence. Do not "fix" this one while applying the date rule.
- **Lists are block style**, one `- value` per line — not `["a", "b"]`. **[Obsidian]**
  flow style is read correctly, but the moment anyone edits a property through Obsidian's
  UI it rewrites every list in the file to block style, producing a diff full of formatting
  churn that hides the real change.
- **Wikilinks are quoted.** `- "[[AGENTS]]"`. **[Obsidian]** requires the quotes; an
  unquoted `[[...]]` is parsed as a nested YAML flow sequence.
- **No markdown in property values.** No bold, no backticks, no inline links.
  **[Obsidian]** does not render markdown in properties — deliberately, since properties are
  meant to be atomic. It will display as literal characters.
- **No nested properties.** The schema is flat. **[Obsidian]** does not support nesting in
  the property UI; a nested block is only visible in source mode.
- **Short enum values are unquoted** (`area`, `type`, `status`, `created_by`); `title` and
  `description` are quoted, since both routinely contain a colon.

### `area` — controlled vocabulary

Pick the single primary domain. For files inside a top-level folder this is just the folder
name; specificity beyond that lives in `tags`. Starting set — extend it for your project,
and record the addition here (and in `log_book/`) before using a new value:

- `meta` — process/governance docs (`AGENTS.md`, `OPEN_QUESTIONS.md`, `log_book/`,
  `front_matter/`).
- `research` — studies and analyses informing a decision (`research/`).
- `project_management` — plans, status, milestones, roadmaps, decision records.
- `operations` — running the thing: runbooks, procedures, drills (`operations/`).
- `<add your domain areas — e.g. product, marketing, legal, finance, content>`

### `type` — controlled vocabulary

- `instructions` — governing project instructions.
- `register` — a living list/tracker (e.g. open questions).
- `readme` — a folder's purpose/index doc.
- `reference` — a standard or reference document.
- `template` — a copy-paste starting point.
- `spec` — a specification meant to be built or executed against.
- `research` — analysis/investigation informing a decision.
- `decision-record` — a captured decision and its rationale.
- `policy` — legal/policy text.
- `runbook` — operational procedures to *execute* on a cadence or trigger (distinct from
  `reference`, which is consulted).
- `values` — canonical values/principles.

### `status` — controlled vocabulary

- `draft` — in progress or not yet approved/publishable.
- `active` — current source of truth; living document.
- `decided` — the decision or point-in-time record it holds is final (may still be
  referenced, not edited often). Covers decision records and published status snapshots.
- `superseded` — replaced by a newer doc; kept for history. Point to the successor in
  `related`, and add `superseded` to `cssclasses`.

## The `related` field

Values are **vault-relative wikilinks without the `.md` extension**, quoted:

```yaml
related:
  - "[[AGENTS]]"
  - "[[research/vendor_comparison]]"
  - "[[project_management/decisions/SD-000_standing-decisions-convention]]"
```

**Why the full path rather than `[[vendor_comparison]]`.** A path means the same thing
regardless of which file holds it. Short links resolve by shortest-unique-name, so the day
two folders each hold a `README` or a `notes`, some links silently retarget. The full path
costs a few characters and removes the failure mode. (In Obsidian, set **Settings → Files
and links → New link format → Absolute path in vault** to have the app produce this form
for you.)

**Where a document defines an alias, the alias may be used instead** — `"[[SD-001]]"` is
clearer than the full slug and resolves because Obsidian resolves aliases in links. This is
the reason decision records carry aliases.

**[Obsidian]** wikilinks in properties become Link objects: clickable, visible in the graph
view and backlinks pane, and queryable with `file.hasLink()` in Bases. Plain path strings
are none of those things — which is what this field used to be.

**Outside Obsidian**, wikilinks do not render as links on GitHub or in most editors. That
was a deliberate trade: the path stays human-readable, and the link graph is the larger
prize.

## Aliases

**[Obsidian]** `aliases` is a default property holding alternative names that resolve in
wikilinks and quick-switcher.

**Required on decision records.** Files are named `SD-<NNN>_<short-slug>.md` but cited as
`SD-001`. Without the alias, `[[SD-001]]` resolves to nothing:

```yaml
aliases:
  - SD-001
```

**Recommended** anywhere a document has a short citable ID or a name people actually use in
conversation. Keep aliases unique across the vault — two documents claiming the same alias
makes both links ambiguous.

## Why `version` is quoted

Worth its own note, because it looks like an inconsistency next to the unquoted dates.

YAML types an unquoted `1.10` as the number `1.1`. Version `1.10` and version `1.1` then
become the same value, the Version Tracking table's ordering guarantee breaks, and Obsidian
registers the property as Number vault-wide, which confirms the damage everywhere. Quoted,
it is Text, and `1.10` sorts after `1.9` as a string only if you pad — which is why ordering
is defined by **row position in the Version Tracking table**, not by sorting the field.

## Working tag set

Tags are open, but reuse a house set so filtering stays reliable. Starting set:
`planning`, `budget`, `risk`, `vendor`, `legal`, `policy`, `status`, `roadmap`,
`conventions`, `index`, `research`, `governance`. Add new tags sparingly and prefer an
existing one.

**[Obsidian]** tags may not contain spaces — use hyphens (`visual-identity`). Nested tags
work with a slash (`legal/privacy`) if the project wants a hierarchy.

## Agent roster

The canonical names used in `created_by`, `reviewed_by`, the `agent` column of `log_book/`,
and the Version Tracking `Author` column. **One name per participant, used everywhere.** Add
a new agent here — and log the addition — before using its name.

| Name | Who / what | Notes |
|---|---|---|
| `<OWNER_NAME>` | Human owner / decision maker | |
| `Claude` | Claude / Claude Code | |
| `Codex` | Codex | |
| `<AGENT_NAME>` | *(add or remove rows to match this project)* | |

Humans and agents share one roster and one field. The previous convention — omit the
creator field to mean "a human wrote this" — made human authorship unqueryable, since
absence is not a value you can filter on. Everyone gets a name.

## Authorship tracking

Two fields capture who has touched a document, so provenance is traceable without reading
the document or parsing the `log_book`. Governed by `AGENTS.md` §6.

### `created_by`

Set **once** by whoever creates the document. **Read-only thereafter** — never modified,
even if recorded incorrectly. If the recorded creator is wrong, the correction path is to
set `status: superseded` on the existing document and create a new one with the correct
value.

### `reviewed_by`

Append-only list of who has **materially edited** the document *after* its creation. The
creator is included if they later edit their own document.

- **FIFO order**: first reviewer first, most recent last.
- **No duplicates**: before appending, check whether you are already in the list.
- **Omit the field entirely** if nobody has edited the document since creation.
- **Trigger**: append at the same time you bump `updated` / `version` on a material edit.

### Why not derive this from the `log_book`?

The `log_book` `agent` column records who was behind each *meaningful decision*, not every
edit — many edits never show up there. These two fields are per-document provenance, not a
decision log.

## Obsidian setup

Two files make the vault behave correctly from first open. Both are one-time.

**1. Property types.** Copy [`obsidian-types.json`](obsidian-types.json) to
`.obsidian/types.json` in the vault root **before opening the vault for the first time.**
Obsidian assigns a type per property *name*, vault-wide, on first encounter — and it infers
from whatever it sees first. A placeholder like `<YYYY-MM-DD>` infers as Text, and every
date in the project is then mistyped until the registry is corrected by hand.

**2. Link format.** Settings → Files and links → **New link format: Absolute path in
vault**, and **Use [[Wikilinks]]: on**. This makes the links Obsidian generates match the
`related` convention above.

Optional, once the vault is populated: create a Base over the governance docs. The schema
supports it directly — for example, everything stale:

```yaml
filters:
  and:
    - 'type == "research"'
    - 'updated < today() - "180d"'
```

## The Version Tracking section

**Required for any document that has been, or is likely to be, materially revised more
than once** — in practice every document at `status: active`, `draft`, or `decided`. The
section is the last `##` in the document body, after the substantive content; nothing
follows it. It is **omitted** from single-purpose artifacts that are not expected to evolve.
When in doubt, include it.

**Exclusions.** Two files are explicitly **exempt**, because they are loaded by every agent
on every session and a per-version change table would bloat the context:

- **`AGENTS.md`** — the governing project instructions.
- **`CLAUDE.md`** — the import wrapper Claude Code loads; its body is a single
  `@AGENTS.md` import line.

For these two, the per-version change history lives in **`log_book/`** (each material edit
appends a `fix` / `decision` / `admin` row naming the file) and, when available, in
version-control history. Their front matter `version` and `updated` fields are **still
maintained** — only the body-level section is excluded. Future files in the same role (any
always-loaded governance doc) inherit the exemption by analogy; add them to this list when
that happens.

The section is a Markdown table with four columns, in this order:

| Version | Date | Author | Description |
|---------|------|--------|-------------|
| `1.0`   | `2026-07-15` | `Claude` | Initial draft consolidating the v0.x notes and the register decisions. |
| `1.1`   | `2026-07-19` | `Codex` | Tightened the §3 scope rule; moved the rationale to `research/`. |
| `2.0`   | `2026-07-22` | `<OWNER_NAME>` | Scope cut: deferred the second workstream out of the first milestone. |

### Field rules

- **`Version`** — mirrors the front matter `version` field. One row per released version.
  Never edit a row in place; a correction is a new row that references what changed (same
  discipline as `log_book/`).
- **`Date`** — `YYYY-MM-DD` the version was released, matching the front matter `updated`
  for that release. No timezone, no time; this is a release-date stamp, not an audit
  timestamp (use `log_book/` for that). **A date may repeat across rows** — several
  material versions in one day is normal; the `Version` column, not the date, distinguishes
  rows.
- **Row order** — ascending version order, **newest at the bottom**. Append after the
  **last existing row in the table**, not after your own most recent row — another agent
  may have added rows since you last read the file. Same discipline as `log_book/`.
- **`Author`** — a **single identifier** (no list, no co-author strings), from the agent
  roster above. The name is whoever actually wrote the change, even if someone else created
  the document.
- **`Description`** — what changed in this version, written so a reader can decide whether
  to read the diff. **Capped at 2,000 characters per row.**

  **Scope — the subject is always *this document*.** A row answers one question: what
  changed inside this file? It is not a session summary, not a research digest, and not a
  cross-file changelog. **The test:** if a sentence would still be true had you never
  opened this document, it belongs somewhere else.

  Three things that are **not** changes to this document:

  | Not this | Because | Where it goes |
  |---|---|---|
  | The **findings** of a doc you referenced | Updating a pointer changes one line here; the referenced doc's conclusions are its own content | That doc's body, and its own Version Tracking row |
  | **Edits to other files** in the same session | Every file records its own changes in its own table; five files touched means five rows in five documents | Each file's own Version Tracking row |
  | **Front matter bookkeeping** — "version 1.5 → 1.6, `updated` bumped, `related` unchanged" | The table already shows version and date, and an unchanged field is not a change | Nowhere — omit it. Mention front matter only for a meaningful change such as `status: superseded`, a retitle, or a schema migration |

  **Length follows scope.** A correctly scoped row is usually 150–400 characters. The 2,000
  cap is a hard ceiling for genuinely large structural changes, not a target; a row past
  ~600 characters should be re-read against the test before committing.

### Why a section, not a `log_book/` table?

`log_book/` is the **project-wide** decision log, one CSV per day, shared by every agent
and every document. The Version Tracking section is the **per-document** history of what
changed in *this* file. They are complementary, not redundant: a reader looking at a single
document gets its own evolution without trawling the shared log; the shared log keeps the
cross-document decisions in one place.

## Maintenance

- **Every Markdown file carries front matter** (`AGENTS.md` §6). When you create or
  materially edit a `.md`, add or update the block and bump `updated` (and `version` if the
  change is material).
- **Every material revision appends a Version Tracking row** (`AGENTS.md` §7) in the same
  edit that bumps `version` / `updated` and rewrites `description`. **Excluded files**
  (`AGENTS.md`, `CLAUDE.md`) skip the body section but still bump `version` / `updated` and
  still log the change in `log_book/`.
- **`created_by` is set on creation and never touched again**; append yourself to
  `reviewed_by` on each material edit (FIFO, no duplicates).
- When a doc is replaced, set its `status: superseded`, add `superseded` to `cssclasses`,
  and add the successor to `related` rather than deleting it. Its Version Tracking stays in
  place — the history is part of the value of a superseded doc.
- Keep `area`, `type`, and `status` within the controlled vocabularies above; propose a
  vocabulary change here (and log it) before inventing a value.
- **Do not rename a property casually.** **[Obsidian]** a property name carries one type
  vault-wide; renaming means editing `.obsidian/types.json` too, or the new name silently
  re-infers.

### Migration policy for existing documents (lazy / forward-only)

When this standard is adopted into a project that already has documents, it applies
**forward-only**:

- **New documents** follow the full rule from creation.
- **Existing documents** are **not** rewritten in a backfill pass. The rule catches up the
  next time each document is materially edited: in that same edit, the agent (a) writes the
  front matter block and a one-sentence current-state `description`, and (b) creates the
  Version Tracking section and appends a row for the new version. Pre-adoption history is
  either a single summarising "earlier revisions" row or omitted — the catch-up is not
  archival.

**What this policy does and does not excuse.** It rules out *one* thing: a bulk backfill
pass over documents nobody is editing. It does **not** excuse leaving a document without
front matter or a Version Tracking section once you are editing it. A missing section on a
file you are actively revising is a defect, not a pending migration.

**One exception: a schema change is a migration, not a lazy catch-up.** If the property
*names* change, the vault must be consistent or
Obsidian types half of it wrong. Do that as one deliberate pass, in binary mode, verifying
that the front matter block and nothing else changed (`AGENTS.md` §8).

## Version Tracking

| Version | Date | Author | Description |
|---------|------|--------|-------------|
| 1.0 | <YYYY-MM-DD> | <AGENT_NAME> | The Markdown front matter standard: an Obsidian-compatible property schema with controlled vocabularies, the agent roster, authorship tracking, the Version Tracking convention, and the migration policy for existing documents. |
