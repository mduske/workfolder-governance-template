---
title: "SETUP — adopting this governance template"
area: meta
type: reference
status: active
version: "1.0"
created: <YYYY-MM-DD>
updated: <YYYY-MM-DD>
tags:
  - governance
  - conventions
  - index
related:
  - "[[README]]"
  - "[[AGENTS]]"
  - "[[OPTIONAL_MODULES]]"
  - "[[front_matter/README]]"
description: "Step-by-step adoption guide: fill the placeholders, choose optional modules, delete the examples, and run the day-one workflow."
created_by: <AGENT_NAME>
---

# SETUP — adopting this governance template

Thirty to sixty minutes, done once. Work top to bottom.

> **Prefer to have an assistant do this?** [`BOOTSTRAP.md`](BOOTSTRAP.md) holds a prompt you
> paste into any AI assistant; it interviews you, instantiates everything below from your
> answers, strips the examples, and verifies the result. This file is the same job by hand —
> and the reference for auditing what the assistant did. Both files are deleted at the end.

## 0. Copy the template into the new project

Copy the **contents** of `governance_template/` to the root of the new project — not the
folder itself. `AGENTS.md`, `CLAUDE.md`, `OPEN_QUESTIONS.md`, `SETTLED.md`, `README.md`,
`OPTIONAL_MODULES.md`, `BOOTSTRAP.md` and `SETUP.md` sit at the root; `log_book/`,
`front_matter/`, `project_management/`, `research/`, `operations/` and `_template_design/`
sit beside them.

`OPEN_QUESTIONS.md` and `SETTLED.md` are a pair — the first is what is still open, the
second is what is settled and binding. Keep both at the root where they are seen.

If the project already has files, the migration policy is **forward-only** — see
`front_matter/README.md` "Migration policy". Do not backfill.

## 1. Fill the placeholders

Every placeholder is an angle-bracketed token. Find them all:

```bash
grep -rnE '<[A-Z_]+>|<YYYY-MM-DD>' . --include='*.md' --include='*.csv*'
```

| Placeholder | Replace with | Appears in |
|---|---|---|
| `<PROJECT_NAME>` | The project's name | `AGENTS.md`, `CLAUDE.md`, `OPEN_QUESTIONS.md`, `SETTLED.md`, `front_matter/README.md`, SD-000 |
| `<OWNER_NAME>` | The human decision maker | `AGENTS.md` §1, the roster in `front_matter/README.md`, `log_book/README.md`, SD-000, module F, templates |
| `<AGENT_NAME>` | Whoever writes the file (`Claude`, `Codex`, …) — this one is **per-file**, not global | every file's `created_by` and Version Tracking `Author` |
| `<TIMEZONE>` | e.g. `America/Chicago (CST/CDT)` | `AGENTS.md`, `log_book/README.md` |
| `SD-NNN` / `Q0N` | Real IDs, once you have records and questions | `SETTLED.md`, `_SD_template.md` |
| `<YYYY-MM-DD>` | Today's date — **leave it unquoted**, or Obsidian types it as text | front matter `created` / `updated`, Version Tracking rows |

Also fill, by hand:

- **`AGENTS.md`** — the one-paragraph project description under the title. An agent reading
  only that file should understand the subject well enough to place a new document sensibly.
- **`front_matter/README.md`** — the `area` vocabulary (add your domain areas), the working
  tag set, and the **agent roster** table.
- **`README.md`** — the map of the repo, once your domain folders exist.

## 2. Choose your folders

The template ships with `log_book/`, `front_matter/`, `project_management/`, `research/`,
and `operations/`. Keep what applies:

- **`log_book/`, `front_matter/`, `project_management/decisions/`** — the governance core.
  Do not remove these; the rest of the system references them.
- **`research/`** — keep unless the project genuinely never investigates anything. It is
  what keeps `OPEN_QUESTIONS.md` a register rather than a filing cabinet.
- **`operations/`** — delete if nothing is running yet. Add it back with the running thing.
- **Your domain folders** — add them now, each with a `README.md` (`AGENTS.md` §4), and add
  their names to the `area` vocabulary in `front_matter/README.md`.

## 3. Choose your optional modules

Read `OPTIONAL_MODULES.md`. Copy the sections that apply into `AGENTS.md` as **appended**
sections (**§13, §14, …** — §12 is Kaizen; do not overwrite it), adjust the bracketed parts,
then **delete `OPTIONAL_MODULES.md`**.

Then **rewrite `AGENTS.md` §11 in place** — do not delete it, or §12 stops being §12.
Replace its body with a one-line record of what was adopted, and **remove
`- "[[OPTIONAL_MODULES]]"` from the file's `related` list.** As it ships, §11 tells the
reader to consult a file you have just deleted.

Most non-code projects want at least **C (research standards)** and **F (human-in-the-loop
boundaries)**. Projects with a review requirement want **D**. Projects touching client or
personal data want **G**.

> **Never insert a section in the middle of `AGENTS.md`.** Other documents cite
> `AGENTS.md §N` by number, including dated status snapshots that must not be rewritten.
> Append, and cross-reference from the related section.

## 4. Delete the examples

Shipped to show shape and tone; all clearly marked:

- `_template_design/` — design notes for the template itself, not for your project
- `log_book/YYYY-MM-DD.csv.example`
- `project_management/decisions/SD-001_EXAMPLE_vendor-selection.md` (and its index row in
  `project_management/decisions/README.md`)
- The example Q-rows and pointer subsection in `OPEN_QUESTIONS.md`, and the example
  constraint and ruled-out rows in `SETTLED.md`
- `OPTIONAL_MODULES.md`, once the modules you chose are copied into `AGENTS.md` (step 3)
- `BOOTSTRAP.md` and this file, `SETUP.md`, once you are done

Keep the templates: `front_matter/_template.md` and
`project_management/decisions/_SD_template.md`.

**Then sweep the references — deleting a file does not delete the links to it.** Search the
project for `OPTIONAL_MODULES`, `BOOTSTRAP`, `SETUP`, `_template_design`, `SD-001_EXAMPLE`
and `csv.example`, and clear every hit. **Four files survive adoption carrying them:**

- **`AGENTS.md`** — the `related` list (`[[OPTIONAL_MODULES]]` is a wikilink that breaks
  the moment the file goes), and §11's body per Phase 2 above.
- **`README.md`** — the `related` list, the "Start here" section (it points at two files
  that no longer exist), the "What's in the box" map, and the design note near the end that
  cites `_template_design/`. Rewrite the map to match what actually remains and add the
  project's own domain folders; replace "Start here" with a one-line note that setup is
  complete.
- **`log_book/README.md`** — the closing sentence of its Example section naming
  `YYYY-MM-DD.csv.example`. The inline example above it stays.
- **`project_management/decisions/README.md`** — the `SD-001` row in its Index table.

A surviving `[[OPTIONAL_MODULES]]` is a broken link in Obsidian; a surviving §11 is a dead
instruction for the next agent. This is the step most often missed, because the files are
gone and the job looks done.

**Adoption edits are part of instantiating v1.0, not a material revision.** Filling
placeholders, choosing modules, and rewriting the `README.md` map all happen before the
project's first real work: every file keeps `version: "1.0"` and a single Version Tracking
row dated the adoption date. §7's bump-on-material-edit rule starts applying from the next
edit after adoption.

## 5. Set the encoding

`AGENTS.md` §8 requires UTF-8, no BOM, LF. **A `.gitattributes` enforcing this ships with
the template** — keep it if the project is under git, delete it if not:

```
* text=auto eol=lf
*.csv text eol=lf
*.md  text eol=lf
```

Verify nothing arrived with a BOM or CRLF:

```bash
grep -rlIP '\xEF\xBB\xBF' . ; grep -rlIP '\r$' .
```

Both should return nothing.

## 6. If you use Obsidian

The front matter schema is Obsidian-compatible by design. Two one-time steps make it behave
correctly — **do them before opening the vault for the first time**, because Obsidian
assigns a type per property *name* vault-wide on first encounter and infers it from whatever
it happens to see first:

1. Copy `front_matter/obsidian-types.json` to `.obsidian/types.json` in the vault root.
2. Settings → Files and links → **New link format: Absolute path in vault**, and
   **Use [[Wikilinks]]: on** — so links Obsidian generates match the `related` convention.

If you skip step 1 and let it infer from a placeholder like `<YYYY-MM-DD>`, every date in
the project types as Text: no date picker, no chronological sorting, no date filters. The
fix is editing `.obsidian/types.json` by hand afterwards.

Not using Obsidian? Nothing above is required — the schema is valid YAML either way, and
`front_matter/obsidian-types.json` can be deleted.

## 7. Day one

1. Create today's log: `log_book/<today>.csv` with the header row
   `timestamp,agent,category,file_affected,statement`.
2. Append an `admin` row recording that the governance was adopted, naming `AGENTS.md`.
3. Open the register: put the first real questions into `OPEN_QUESTIONS.md` as `Q01`, `Q02`,
   … and log a `question` row for each.
4. If a decision has already been made that the project depends on, write it up as `SD-001`
   from the template and add its constraints to `SETTLED.md` — do not leave it in a chat log.
   Anything already ruled out goes in the ledger's "Ruled out" table, which is often the
   more useful half on day one.
5. Tell every agent working the project: **read `AGENTS.md` in full at the start of each
   session.** For Claude Code, `CLAUDE.md` handles this — its body is the `@AGENTS.md`
   import, which inlines the canonical file at session start, where a Markdown link would
   simply not be followed. For a chat tool with a project
   instructions field, point that field at `AGENTS.md` rather than pasting a copy — a
   pasted copy is the drift you are trying to prevent.

## 8. What to check a month in

The system decays quietly. Six checks:

- **Is the log being written during sessions, or reconstructed at the end?** Reconstructed
  logs are fiction.
- **Has any Q-row grown past ~2,000 characters?** That's analysis leaking into the register
  (§3). Move it to `research/` and leave a pointer.
- **Is `OPEN_QUESTIONS.md` the only place pending work lives?** A "TBD" in a plan or an
  open-items table inside a standing decision means the register is no longer complete.
- **Is `SETTLED.md` current, and does anyone read it?** A ledger missing the last three
  decisions is worse than none — an agent will trust it. Check that every accepted record's
  constraints are in it, and that nothing has been `drifting` for a month without a plan.
- **Is the register shrinking as decisions land?** If questions only ever accumulate, the
  §9.4 sweep is being skipped and the decisions are not narrowing anything.
- **Do documents you edited last week have Version Tracking rows for those edits?** If not,
  §7 has stopped being followed and the per-document history is already gone.

## Version Tracking

| Version | Date | Author | Description |
|---------|------|--------|-------------|
| 1.0 | <YYYY-MM-DD> | <AGENT_NAME> | Step-by-step guide to adopting the template into a new project: fill the placeholders, choose folders and optional modules, delete the examples, set the encoding, wire up Obsidian, and run the day-one workflow. |
