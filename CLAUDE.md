---
title: "<PROJECT_NAME> — pointer to AGENTS.md"
aliases:
  - CLAUDE
area: meta
type: instructions
status: active
version: "1.0"
created: <YYYY-MM-DD>
updated: <YYYY-MM-DD>
tags:
  - instructions
  - governance
  - index
related:
  - "[[AGENTS]]"
description: "Thin pointer file: Claude Code loads CLAUDE.md, but all project instructions live in AGENTS.md so the two cannot drift."
created_by: <AGENT_NAME>
---

# CLAUDE.md

**The canonical instruction set for this project is [`AGENTS.md`](AGENTS.md).**

Claude Code loads `CLAUDE.md`; Codex loads `AGENTS.md`. To keep a single source of
truth and prevent the two from drifting, this file holds no instructions of its own —
it only points at the canonical file.

**Before doing any work on <PROJECT_NAME>, read [`AGENTS.md`](AGENTS.md) in full and follow
it exactly.** It governs the decision log (§1), the duty to surface conflicts rather than
agree (§2), open-question tracking (§3), file and README discipline (§4), conservative estimation (§5), Markdown front matter (§6), the
Version Tracking section (§7), file encoding (§8), standing decisions — the `SD` series
and the `SETTLED.md` constraints ledger you must read before proposing anything (§9) — and
multi-agent conduct (§10).

Do not add project instructions here. If instructions change, edit `AGENTS.md` only.
