---
title: "Obsidian alignment — why the front matter schema is shaped this way"
area: meta
type: research
status: decided
version: "1.0"
created: 2026-07-27
updated: 2026-07-27
tags:
  - conventions
  - obsidian
  - research
related:
  - "[[front_matter/README]]"
  - "[[AGENTS]]"
description: "Analysis of the ten friction points between a conventional front matter block and Obsidian's property model, and the design taken for each."
created_by: Claude
---

# Obsidian alignment — why the front matter schema is shaped this way

Design note for the template itself, not for the projects that adopt it.
**Delete `_template_design/` on adoption** — it explains why the standard looks the way it
does, which the adopting project does not need to carry.

## Why this matters

The v1.0 standard was designed for agents reading files. Obsidian is the most common tool a
human uses to *read the same vault*, and its Properties system (since v1.4) types every
front matter key vault-wide, drives the graph, and feeds the Bases database views. A
standard that Obsidian cannot type correctly is a standard that produces a text column
where a date column was wanted, and an invisible graph where a link graph was wanted.

Ten friction points were found. Seven were mechanical, three were genuine forks.

## What Obsidian actually provides

| Concept | Detail |
|---|---|
| Default properties | `tags`, `aliases`, `cssclasses` — reserved names with built-in behaviour |
| Publish properties | `publish`, `permalink`, `description`, `image`, `cover` |
| Types | Text, List (`multitext`), Number, Checkbox, Date, Date & time, Tags |
| Type registry | `.obsidian/types.json` — one type per property **name**, vault-wide |
| Deprecated | `tag`, `alias`, `cssclass` — support dropped in Obsidian 1.9 |
| Not supported | Nested properties, markdown in property values, bulk editing in-app |

Two consequences shape everything below. First, **a property name has one type across the
whole vault** — so `updated` cannot be a Date in one file and Text in another; the first
assignment wins and the rest silently mistype. Second, **wikilinks in properties become
Link objects automatically**, which is the only way a `related` field participates in the
graph, the backlinks pane, and `file.hasLink()` filters.

## The ten findings

### 1. Quoted dates are Text, not Date — the highest-cost defect

v1.0 wrote `updated: "2026-07-15"`. The quotes make it a **Text** property. Obsidian's date
picker is unavailable, chronological sorting is lexicographic-by-accident, the `Earliest` /
`Latest` summaries in Bases return nothing, and every date filter
(`updated > today() - "30d"`) fails.

**Change:** dates are unquoted. `updated: 2026-07-15`.

This is the one change that would be expensive to make later — once `updated` is registered
as `text` in a vault's `types.json`, every note carries the wrong type until the registry is
edited by hand.

### 2. `version: "1.0"` must stay quoted — for the opposite reason

Unquoted, YAML parses `1.10` as the number `1.1`, which collides with `1.1` and destroys the
minor sequence the versioning rule depends on. Obsidian would type it Number and confirm the
damage.

**Change:** none, but the rule is now stated explicitly with the failure named — because an
agent applying finding #1 mechanically will "fix" this one too.

### 3. `related` held plain paths, so the graph was empty

v1.0 wrote `related: ["research/vendor_comparison.md"]`. Obsidian sees a list of strings.
No graph edge, no backlink, nothing clickable, and `file.hasLink()` returns false.

**Change:** vault-relative wikilinks, quoted, extension dropped —
`related: ["[[research/vendor_comparison]]"]` written as a block list.

Vault-relative rather than short (`[[vendor_comparison]]`) preserves the v1.0 property that
a link means the same thing regardless of which file holds it. Short links resolve by
shortest-unique-name and break silently when two folders hold the same basename. The cost
is that GitHub renders wikilinks as literal text; that was accepted, since the graph is the
larger prize and the path is still readable.

Where a document defines an alias (see #5), the alias may be used instead —
`"[[SD-000]]"` — because Obsidian resolves aliases in links.

### 4. Hyphenated keys force bracket syntax

`ai-creator` and `ai-reviewer` are legal YAML and legal Obsidian, but in both Bases and
Dataview `note.ai-creator` parses as *subtraction*. Every query touching authorship needed
`note["ai-creator"]`.

**Change:** `created_by` and `reviewed_by`. Underscores are identifier-safe in both engines.

The rename carried a second improvement. v1.0 signalled human authorship by **omitting**
`ai-creator` — which meant "who wrote this?" had no answerable form for human-written docs:
absence is not a queryable value. In the schema as shipped, every document carries `created_by`, drawn from
the same roster, so `created_by == "Claude"` and `created_by == "<OWNER_NAME>"` are both
real queries. The AI-vs-human distinction moved from field-absence to roster membership.

### 5. `aliases` was unused, and the ADR naming convention needed it

Decision records are named `SD-<NNN>_<short-slug>.md`, but they are *cited* as `SD-001`.
Without an alias, `[[SD-001]]` does not resolve and every citation must spell the full slug.

**Change:** `aliases` (an Obsidian default property) is now required on decision records and
recommended anywhere a document has a short citable ID. `SD-001` resolves; so does
`[[SD-001]]` inside a `related` list.

### 6. `summary` renamed to `description`

`description` is Obsidian's reserved Publish property for exactly this content — the
one-sentence "what is this" that feeds link previews. Aligning makes the vault a drop-in
Obsidian vault with no mapping layer, and matches the wider markdown ecosystem (Hugo,
Jekyll, Pandoc) at the same time.

**Change:** `summary` → `description`. The discipline attached to it is unchanged: pure
description of the current state, never version history.

### 7. `created` was missing

v1.0 tracked only `updated`. Obsidian's convention pairs `created` with it, and the pair is
what makes age and staleness queryable — "research docs not touched in six months",
"everything created since the last milestone". `file.ctime` is not a substitute: it is
filesystem metadata and does not survive a copy, a clone, or a sync.

**Change:** `created` added as a required Date, set once and never edited.

### 8. Flow-style lists get rewritten by Obsidian

v1.0 wrote `tags: ["a", "b"]`. Obsidian reads it correctly, but the moment a human edits any
property in that note through the UI, Obsidian rewrites **all** lists to block style. The
result is a diff full of formatting churn that hides the real change — the exact failure
`AGENTS.md` §8 exists to prevent, arriving through a different door.

**Change:** all lists are block style, matching what Obsidian itself writes. Agent-written
and human-edited files are now byte-identical in shape.

### 9. Markdown and nesting in property values

Obsidian does not render markdown in properties (deliberately — properties are meant to be
atomic) and does not support nested properties in the UI. v1.0 said nothing about either,
and `description` fields were drifting toward backticks and emphasis.

**Change:** stated as rules. Property values are plain text; the schema stays flat.

### 10. No type registry shipped

Property types live in `.obsidian/types.json`, one entry per property name. Without it, the
first note Obsidian opens decides every type by inference — and inference on a placeholder
like `<YYYY-MM-DD>` gives Text, permanently.

**Change:** `front_matter/obsidian-types.json` ships with the template, to be copied into
`.obsidian/types.json` before the vault is first opened.

## What was deliberately not changed

- **`title` kept**, though Obsidian uses the filename. It is required by non-Obsidian
  consumers and by the H1-mirroring rule, and it collides with nothing.
- **`area`, `type`, `status` kept as-is.** No collision with reserved names; typed `text` so
  they group cleanly in Bases.
- **`log_book/` stays CSV.** It is a log, not a note; making it markdown to get it into the
  graph would cost the append-only guarantee and the CSV tooling for a benefit nobody asked
  for.
- **Version Tracking stays a markdown table.** Obsidian renders it; there is nothing to fix.
- **`publish` not adopted.** Named in the standard as available, but governance docs are
  rarely published and a default of `false` on every file is noise.

## Migration cost

For a project already using v1.0, this is a mechanical rewrite of every front matter block:
four key renames, three quoting changes, one list-style change, two added keys. It is
exactly the "bulk edit" that `AGENTS.md` §8 warns about — do it in binary mode, verify the
byte-level diff, and expect the front matter block and nothing else to change.

The `front_matter/README.md` migration policy applies in the usual way for anything the
script cannot reach.

## Version Tracking

| Version | Date | Author | Description |
|---------|------|--------|-------------|
| 1.0 | 2026-07-27 | Claude | Initial analysis. Ten findings against Obsidian's Properties model, the three that were genuine forks (`related` link form, authorship key naming, `summary` vs `description`) with the option taken and why, five items deliberately left unchanged, and the migration cost. |
