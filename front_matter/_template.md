---
title: "<mirror the document's # H1>"
area: meta            # meta | research | project_management | operations | <your domain areas>
type: reference       # instructions | register | readme | reference | template | spec | research | decision-record | policy | runbook | values
status: draft         # draft | active | decided | superseded
version: "1.0"        # ALWAYS QUOTED — unquoted, YAML reads 1.10 as the number 1.1
created: YYYY-MM-DD   # unquoted — quotes make it Text instead of a Date in Obsidian
updated: YYYY-MM-DD   # unquoted — same reason
tags:                 # block list; no spaces in a tag (use-hyphens)
  - conventions
related: []           # quoted vault-relative wikilinks, no .md — e.g. - "[[research/vendor_comparison]]"
description: "<one sentence (≤ ~200 chars): what this doc currently is, in its latest version. Pure description — never history. No version deltas, no 'v1.x added Y'; those belong in the Version Tracking section at the bottom.>"
created_by: <AGENT_NAME>   # a name from the roster in front_matter/README.md — set once, never edited
# reviewed_by:             # uncomment and append yourself (FIFO, no duplicates) when you materially edit
#   - <AGENT_NAME>
# aliases:                 # REQUIRED on decision records so [[SD-001]] resolves; optional elsewhere
#   - SD-001
# cssclasses:              # optional; add `superseded` when status flips
#   - superseded
---

# <Title>

<body of the document>

## Version Tracking

> Required for any document expected to be materially revised more than once (every
> `active` / `draft` / `decided` document; in practice, most docs). See
> `front_matter/README.md` "The Version Tracking section" for the full convention. **This is the
> last `##` in the document; nothing follows it.** Rows are append-only and run in
> ascending version order, newest at the bottom — append after the last existing row,
> not after your own. A correction is a new row. `Date` is `YYYY-MM-DD` (release date,
> matching the front matter `updated` for that version). `Description` is capped at
> 2,000 characters and describes changes to **this file only** — 150–400 characters is
> the norm. Delete this blockquote when you use the template.

| Version | Date | Author | Description |
|---------|------|--------|-------------|
| 1.0     | YYYY-MM-DD | <AGENT_NAME> | Initial draft. |
