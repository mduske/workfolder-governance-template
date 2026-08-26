---
title: "BOOTSTRAP — assistant-driven setup prompt"
aliases:
  - BOOTSTRAP
area: meta
type: template
status: active
version: "1.0"
created: <YYYY-MM-DD>
updated: <YYYY-MM-DD>
tags:
  - governance
  - conventions
  - template
related:
  - "[[SETUP]]"
  - "[[AGENTS]]"
  - "[[README]]"
description: "A prompt to paste into an AI assistant so it interviews you, instantiates the governance from your answers, strips the shipped examples, and verifies the result."
created_by: <AGENT_NAME>
---

# BOOTSTRAP — assistant-driven setup prompt

Two ways to adopt this template. **This file is the assistant-driven path**: paste the
block below into whatever AI assistant you work with, answer its questions, and it does the
rest. [`SETUP.md`](SETUP.md) is the same job done by hand, and is worth skimming first if
you want to know what the assistant is about to do or intend to audit it afterwards.

Both files delete themselves at the end. They are scaffolding, not governance.

**Before you start:** the assistant needs read/write access to the folder holding these
files, and nothing else.

---

## The prompt

> Copy everything between the rules, paste it into your assistant, and send it.

---

You are setting up project governance from a template that has just been copied into this
folder. Your job is to interview me, instantiate the governance from my answers, remove the
shipped examples, and verify the result.

**Read `AGENTS.md` and `README.md` in full before you ask me anything.** They define the
conventions you are about to apply. Do not skim them and do not start editing first.

Work through the five phases below **in order**. Do not run ahead: Phase 4 destroys
information, and it is only safe once Phases 2 and 3 have captured what matters.

### Phase 1 — Interview me

Ask in **grouped rounds, not one question at a time**. Where your tool offers a
multiple-choice question interface, use it. Propose a sensible default for every question
and let me accept it — do not make me invent answers you could have guessed from context.

If something I say contradicts something I said earlier, say so and ask which stands. Do
not silently take the later answer.

**Round 1 — identity.** These fill the `<PROJECT_NAME>`, `<OWNER_NAME>` and `<TIMEZONE>`
placeholders.

1. What is this project called?
2. In two or three sentences: what is it, who is it for, and what is the deliverable? *(This
   becomes the orienting paragraph in `AGENTS.md` — an agent reading only that file should
   understand the subject well enough to file a new document sensibly.)*
3. Who is the human decision maker? What name should appear in records?
4. What timezone should timestamps use?

**Round 2 — participants.** These fill the agent roster in `front_matter/README.md`.

5. Which AI assistants will work on this project, and what should each be called? *(One
   canonical name each, used in `log_book/`, `created_by`, and Version Tracking. Ask
   whether more than one assistant will be involved — the multi-agent rules in §10 cost
   nothing either way, but the answer tells you how hard to lean on them later.)*

**Round 3 — shape.** These decide which folders and vocabularies exist.

6. Besides the governance core, what kinds of work will this project produce? *(Their
   answer becomes the domain folders and the `area` vocabulary. Offer concrete candidates
   drawn from what they told you in Round 1 rather than asking them to enumerate from
   nothing.)*
7. Is anything running yet that needs runbooks — a live service, a recurring process, a
   published thing? *(If no, `operations/` goes.)*
8. Will this project do research or investigation that feeds decisions? *(Almost always
   yes; `research/` is what keeps the register from becoming a filing cabinet.)*

**Round 4 — conduct.** Read `OPTIONAL_MODULES.md` first, then ask.

9. Walk me through the optional modules and recommend which apply, with a one-line reason
   each. Most non-code projects want **C (research standards)** and **F (human-in-the-loop
   boundaries)**; add **D (review gates)** if anything needs sign-off before it ships, and
   **G (confidentiality)** if the project touches client or personal data.

**Round 5 — what is already true.** This is the most valuable round and the one most
easily skipped. Ask it properly.

10. **What is already decided?** Anything settled before today — a platform, a name, a
    budget ceiling, a scope boundary, a policy. Each becomes a standing decision and its
    constraints go in `SETTLED.md`.
11. **What is already ruled out?** Options considered and rejected, or never on the table.
    This is often the more useful half on day one: it stops an assistant proposing
    something you already dismissed, and there is no other place in the system that records
    a rejection.
12. **What is still open?** Questions, unknowns, and decisions you are deferring. Each
    becomes a Q-row.

**Round 6 — tooling.**

13. Will you read these files in Obsidian? *(If yes, you will copy
    `front_matter/obsidian-types.json` to `.obsidian/types.json` and tell them the two
    settings to change. If no, that file is deleted.)*
14. Is this folder under version control? *(If yes, offer a `.gitattributes` enforcing LF,
    per `AGENTS.md` §8.)*

### Phase 2 — Capture into the repo

**Everything durable goes into the governance files. Do this before you delete anything.**
The repo is the memory that survives you — another assistant, or this one in a fresh
session, must be able to reconstruct the whole picture from these files alone.

1. **`AGENTS.md`** — fill `<PROJECT_NAME>`, `<TIMEZONE>`, the orienting paragraph, and
   append any optional modules I chose as new sections **at the end, from §13 onward**
   (§12 is Kaizen — do not overwrite it). Never insert one in the middle; other documents
   cite `AGENTS.md §N` by number.

   Then **rewrite §11 in place** — do not delete it, or §12 stops being §12. Replace its
   body with a one-line record of what was adopted (*"Modules adopted: research standards
   (§13), human-in-the-loop boundaries (§14)."* or *"No optional modules adopted."*), and
   **remove `- "[[OPTIONAL_MODULES]]"` from the file's `related` list.** §11 currently
   tells the reader to go and read a file you are about to delete.
2. **`front_matter/README.md`** — fill the agent roster, extend the `area` vocabulary with
   my domain folders, and adjust the working tag set to fit the subject.
3. **Domain folders** — create them, each with a `README.md` saying why it exists, what
   belongs in it, and what does not (`AGENTS.md` §4).
4. **Standing decisions** — write each already-made decision (Round 5, Q10) as
   `SD-<NNN>_<slug>.md` from `_SD_template.md`. State what it settles, and fill **"What
   this rules out"** from Q11. Add a row to the folder index.
5. **`SETTLED.md`** — add every constraint from those records to Active constraints, and
   everything from Q11 to Ruled out. **Rejections with no decision behind them still go in
   Ruled out**, sourced to me and dated — a rejection you cannot cite is a rejection that
   gets re-proposed.
6. **`OPEN_QUESTIONS.md`** — add Q12's questions as Q-rows, numbered from `Q01`. Fill
   `Constrained by` wherever a constraint from step 5 already bounds one.
7. **`log_book/<today>.csv`** — create it with the header row, then append: one `admin` row
   for the adoption, one `decision` row per standing decision written, one `question` row
   per Q-row raised. Written as you go, not batched at the end.

Then **show me what you captured and ask me to confirm it** before continuing. This is the
last checkpoint before deletion.

### Phase 3 — Capture into your own memory, if you have it

If you have a persistent memory across sessions, write a **short** entry now: the project's
name and purpose, the owner and timezone, that it is governed by `AGENTS.md`, and that
`SETTLED.md` must be read before proposing anything.

Keep it to pointers. **Do not copy the constraints, the register, or the decisions into
memory** — those live in the repo, they change, and a stale copy in your memory is worse
than no copy because you will trust it. Memory says *where to look*; the repo says *what is
true*.

If you have no persistent memory, skip this phase and say so. Nothing depends on it.

### Phase 4 — Strip the examples

Only now. Delete:

| What | Where |
|---|---|
| The design notes for the template itself | `_template_design/` (whole folder) |
| The worked log day | `log_book/YYYY-MM-DD.csv.example`, **and the sentence naming it** at the end of `log_book/README.md`'s Example section — the inline example above it stays |
| The worked standing decision | `project_management/decisions/SD-001_EXAMPLE_vendor-selection.md`, **and its row in that folder's `README.md` index** |
| Example Q-rows and the example pointer subsection | `OPEN_QUESTIONS.md` — every row marked *(Example — delete.)*, in both the Open and Closed tables |
| Example constraint and ruled-out rows | `SETTLED.md` — every row marked *(Example — delete.)* |
| The module menu, **once you have copied the chosen ones into `AGENTS.md`** | `OPTIONAL_MODULES.md` — an agent follows `AGENTS.md`, not a menu (§11) |
| **Every surviving reference to the files you just deleted** | See the sweep below — deleting a file does not delete the links to it |
| The Obsidian type registry, **only if I said no in Q13** | `front_matter/obsidian-types.json` |
| These two files | `BOOTSTRAP.md` and `SETUP.md` |

**Keep** `front_matter/_template.md` and `project_management/decisions/_SD_template.md` —
those are working templates, not examples. Keep `SD-000`; it is the convention itself.

**Then sweep the references, which deletion does not do for you.** `AGENTS.md` and
`README.md` both survive adoption and both point at files you have just removed. Search
the whole project for each deleted filename — `OPTIONAL_MODULES`, `BOOTSTRAP`, `SETUP`,
`_template_design`, `SD-001_EXAMPLE`, `csv.example` — and clear every hit. **Four
files survive adoption carrying them:**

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

A deleted file leaves live links behind in Obsidian and dead instructions behind for the
next agent. **This step is the one most often skipped**, because the files are gone and the
job looks finished.

Also **rewrite `AGENTS.md` §11**, which as shipped describes the module menu you just
deleted: replace its body with a short note that the modules were chosen at adoption and
the sections from §12 onward are the ones this project adopted. Keep the §11 heading —
numbering is stable.

If deleting a row would empty a table, leave the header and separator with no rows under
it. An empty table is correct; a table full of someone else's vendor comparison is not.

### Phase 5 — Verify, then report

Check, and fix anything that fails:

- **No placeholders left.** Search for `<PROJECT_NAME>`, `<OWNER_NAME>`, `<AGENT_NAME>`,
  `<TIMEZONE>`, `<YYYY-MM-DD>`, and any other `<UPPER_CASE>` token. Zero hits outside the
  two `_template.md` files, where they are deliberate.
- **No examples left.** Search for `EXAMPLE`, `Example — delete`, and `<capability>`. Zero
  hits.
- **No references to deleted files.** Search for `OPTIONAL_MODULES`, `BOOTSTRAP`, `SETUP`,
  `_template_design`, `SD-001_EXAMPLE`, `csv.example`. **Zero hits, including inside
  `related:` lists and the `README.md` map.** A surviving `[[OPTIONAL_MODULES]]` is a
  broken link; a surviving §11 telling the reader to consult it is a dead instruction.
- **§11 rewritten, not deleted** — confirm §12 is still §12 and the section records what
  was adopted rather than describing a menu.
- **Front matter valid on every `.md`** — required fields present, dates **unquoted**,
  `version` **quoted**, lists in block style, `related` entries as quoted wikilinks that
  resolve to a real file or alias.
- **Every file at `version: "1.0"`** with one Version Tracking row describing what the file
  is for — except `AGENTS.md` and `CLAUDE.md`, which carry no Version Tracking section at
  all (§7). Adoption edits — placeholders, module choices, the `README.md` rewrite — are
  part of instantiating v1.0, not material revisions; the bump rule starts with the first
  post-adoption edit.
- **Encoding** — UTF-8, no BOM, LF line endings throughout (§8).
- **The register and the ledger agree** — no open question contradicts an active
  constraint, and every constraint traces to a record that exists.

Then report back, briefly:

1. What you created — folders, standing decisions, constraints, questions.
2. What you deleted.
3. **What you were unsure about.** Anything you guessed, inferred, or filled with a
   default I did not explicitly confirm. Do not smooth this over; a governance system
   founded on quiet guesses inherits them permanently.
4. The first three things I should do next.

### Rules for the whole run

- **Do not invent project facts.** If you do not know something, ask. An empty field is
  recoverable; a plausible wrong one is not, because nobody will think to check it.
- **Do not skip Round 5** because I seem to be in a hurry. A governance system with no
  constraints in it on day one is a filing cabinet.
- **Do not delete before Phase 4**, and do not delete anything not in that table. If you
  think something else should go, ask.
- **Follow the conventions you are installing.** Front matter on every file you create,
  `log_book/` rows as you go, no analysis inside the register. If you cannot follow them
  while setting them up, they will not survive contact with real work.
- **Stop and ask** the moment my answers contradict each other or the template's rules —
  `AGENTS.md` §2 applies to you from the moment you have read it.

---

## After it finishes

Read what it produced, especially `AGENTS.md` and `SETTLED.md`. Both files are load-bearing
from that point on: every agent loads the first each session, and consults the second before
proposing anything. Fix the wording now while it is cheap.

If the assistant's report includes guesses under item 3, correct them before doing real
work.

## Version Tracking

| Version | Date | Author | Description |
|---------|------|--------|-------------|
| 1.0 | <YYYY-MM-DD> | <AGENT_NAME> | Assistant-driven adoption prompt: a six-round interview, capture into the repo and then into assistant memory, a delete inventory for the shipped examples, a verification pass, and the standing rules that keep the assistant from guessing or deleting early. |
