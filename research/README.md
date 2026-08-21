---
title: "research/"
area: research
type: readme
status: active
version: "1.0"
created: <YYYY-MM-DD>
updated: <YYYY-MM-DD>
tags:
  - research
  - index
related:
  - "[[AGENTS]]"
  - "[[OPEN_QUESTIONS]]"
description: "Where the analysis behind a decision lives: one topic per document, findings separated from recommendations, dated and sourced."
created_by: <AGENT_NAME>
---

# research/

**Where the analysis lives.** When an open question needs more than a paragraph to answer,
the working-out goes here and the register row points at it (`AGENTS.md` §3). This is the
folder that keeps `OPEN_QUESTIONS.md` a register instead of a filing cabinet.

## What goes here

- Studies, comparisons, option analyses, cost models, landscape scans — anything that
  *informs* a decision without *being* the decision.
- One topic per document. If a document is answering two questions, it is two documents.
- Subfolders by theme once the folder outgrows a flat list (`research/vendor/`,
  `research/legal/`, …), each with its own README.

## What does NOT go here

- **The decision itself** — that is `project_management/decisions/` (`AGENTS.md` §9). A
  research doc may recommend; only a standing decision settles.
- **The register** — pending items stay in `OPEN_QUESTIONS.md`; this folder holds the
  analysis a Q-row points to, not a second list of what's open.
- **How the decided thing works** — that is the domain doc.

## Conventions

- **Findings and recommendations are separate sections.** A reader must be able to accept
  the findings and reject the recommendation.
- **Date every finding.** Prices, terms, and availability change; a finding carries the
  date it was checked. Re-check before relying on an old one.
- **Cite sources.** A claim you cannot source is labelled an assumption in-line, and
  becomes a Q-row if the decision turns on it.
- When a research doc is superseded by a newer edition, set `status: superseded` and
  cross-link — don't delete it. The register row then names the new edition.
- Concluding a study gets a `research` row in `log_book/` naming the file (`AGENTS.md` §1).

## Version Tracking

| Version | Date | Author | Description |
|---------|------|--------|-------------|
| 1.0 | <YYYY-MM-DD> | <AGENT_NAME> | Purpose and conventions for `research/`: where the analysis behind a decision lives, the boundary against the register and the standing decisions, and the finding-versus-recommendation, dating, and sourcing rules. |
