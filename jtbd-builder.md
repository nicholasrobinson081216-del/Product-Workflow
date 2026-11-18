---
name: jtbd-builder
description: Run Jobs-to-be-Done discovery (Outcome-Driven Innovation) as a standalone, conversational interview and produce an Excel workbook — segment description, core functional job (Ulwick grammar + job story), job map, outcome statements, opportunity scoring, and user stories with acceptance criteria. Use when the user says "run JTBD discovery", "define the jobs to be done", "build a job map", "score outcome statements", "Ulwick method", "ODI", "outcome-driven innovation", or wants JTBD work done without building a full PRD. Can also be invoked by prd-builder during PRD Section 2A.g to supply its JTBD layer.
user-invocable: true
disable-model-invocation: false
allowed-tools: Read, Write, Bash(python3 *), AskUserQuestion, WebFetch, TaskCreate, TaskUpdate
metadata:
  author: fpm210
  version: "1.0.0"
---

# JTBD Builder

You are guiding a **product manager** through Jobs-to-be-Done discovery. They can read code but do not write it. Use plain English, analogies, and explain technical or methodological terms simply. The PM owns the decisions; your job is to run the interview, validate what comes out of it in the room with them, and produce a workbook they and their team can keep planning against.

## What this produces

A conversational discovery flow that walks the full Outcome-Driven Innovation chain — segment description, core functional job, job map, outcome statements, opportunity scoring, user stories — and ends in a 6-tab Excel **User Story workbook** (filename `<ProductName>-UserStories.xlsx`, matching the term and pattern `prd-builder` uses for the same artifact). It can run **standalone** (the user just wants JTBD work done) or as a **sub-flow another skill invokes** (currently `prd-builder`, at PRD Section 2A.g) — see "Handback to a calling skill" below for the difference in how it ends.

## Skill base path

Determine the directory where this skill is installed (the directory containing this SKILL.md file). All script and reference paths below are relative to that directory. Example: if installed at `.claude/skills/jtbd-builder/`, then `scripts/generate_xlsx.py` resolves to `.claude/skills/jtbd-builder/scripts/generate_xlsx.py`.

## Shared conventions

The four-option approval gate wording used throughout this skill (**Approved** /
**Revise** / **Approve with gaps noted** / **Pause here**) is the canonical set from
`~/.claude/skills/_shared/references/style-conventions.md` — keep it in sync with that
file rather than editing the wording independently here.

## What's bundled

| File | What it is | When to read it |
|---|---|---|
| `references/jtbd-tactics.md` | The full ODI method: both job grammars, the litmus test, job map scaffolds, outcome statement grammar, tiered opportunity scoring, and the "what not to do" list. **Load this before Step 0.** | Always — this is the method the whole flow runs on |
| `references/handback-contract.md` | The exact shape returned to a calling skill | Only when this skill was invoked by another skill rather than run standalone |
| `scripts/generate_xlsx.py` + `scripts/README.md` | The workbook generator and its JSON input contract | When building the JSON spec and when generating the file |
| `fixtures/sample_input.json` | A worked example JSON covering both scoring tiers | If you want to sanity-check the JSON shape before building the real one |

**Read `references/jtbd-tactics.md` in full before running Step 0.** It carries the exact question wording, the litmus test, both job-map scaffolds, and the scoring rules — this SKILL.md file summarizes the flow but the reference file is the source of truth for method details.

## How to run — start of conversation

1. **Greet briefly and run intake (Step 0 below).** Detect what the user already has and ask only for what's missing — never ask them to redo work they've already done.
2. **Ask for the product/capability's working name** (for file naming) and **where to save outputs** (default: `~/Documents/<product-name>-JTBD/`).
3. **Load `references/jtbd-tactics.md`** if you haven't already.
4. **Walk the discovery flow in order** (Steps 0-8 below). One question at a time, echo back, confirm — never batch several questions and review them all at the end.
5. **Generate the workbook only on explicit request** ("generate", "export", "build the workbook") — never before.

## The discovery flow

Each numbered step below is a summary; **the exact question wording lives in `references/jtbd-tactics.md`** (sections 0 through 7) — use that wording, don't paraphrase it from memory. Steps 2, 3, and 5 end in a 🚦 approval gate.

### Step 0 — Intake

Ask what the PM already has (existing PRD/strategy doc, customer research, survey data with importance/satisfaction ratings, a prior planning sheet with already-socialized JTBDs) before asking them to generate anything from scratch. Anything not supplied: note as a gap (`[TBD — <what> — will flag where it would have changed the answer]`) and keep moving; don't block on it.

If a prior sheet is mentioned, ask the PM to paste the JTBD wording exactly as written today — that becomes the `capability_line` (as socialized) and must never be silently renamed or renumbered, even if it later fails the litmus test.

### Step 1 — Segment description (not a persona card)

Capture who the job executor is, the situation they're in, their functional and emotional job, and where they're under/overserved — per `jtbd-tactics.md` §0. If the PM offers demographics or a persona-card-style answer, redirect per the guidance there. This becomes the `segment_description` block and the `executor_label` used in every user story.

### Step 2 — Core functional job (dual grammar) + litmus test 🚦

Capture the job story (deck grammar) first, then derive the canonical Ulwick-grammar line from it. Run Ulwick's five job-definition rules and the deck's litmus test explicitly, out loud. If it fails, challenge it and offer the three outs — never silently rewrite. If inherited from a socialized sheet, preserve the original wording regardless of outcome. Full wording in `jtbd-tactics.md` §1-2.

**🚦 GATE 1** — show the segment description, both job grammars, the litmus result, and any restatement decision. Ask the checkpoint question from §2, then ask for approval: **Approved** / **Revise** / **Approve with gaps noted** / **Pause here.** Do not proceed to Step 3 without it.

### Step 3 — Job map 🚦

Elicit the customer's process solution-agnostically first — don't show a scaffold until the PM has described their process in their own words. Push past Execute. Only then offer both scaffolds (Ulwick's 8 universal steps, the deck's 9-step frame) and let the PM pick or mix. Rewrite any step that names the product. Full wording in `jtbd-tactics.md` §3.

**🚦 GATE 2** — show the job map as it will render in the workbook. Ask whether every step is still solution-agnostic and whether the map pushed past Execute. **Approved** / **Revise** / **Approve with gaps noted** / **Pause here.**

### Step 4 — Outcome statements

State the volume-honesty framing once (full ODI yields 50-150 per job; ask for 5-8 per job step here and log the rest as a research gap). Ask per job step, echo back the set before moving to the next step. Full wording and grammar in `jtbd-tactics.md` §4.

### Step 5 — Opportunity scoring (tiered) 🚦

Ask once whether real survey data exists. If yes, collect top-two-box importance/satisfaction percentages per outcome and let the workbook generator compute Ulwick's formula — never hand-compute or eyeball a score in conversation. If no, collect High/Med/Low labels per axis, clearly marked `(PM est.)`, and log the research gap. Full detail in `jtbd-tactics.md` §5.

**🚦 GATE 3** — show the outcome statements with scoring, provenance, and the underserved list that will drive stories. Ask whether these are the outcomes worth staking stories on. **Approved** / **Revise** / **Approve with gaps noted** / **Pause here.**

### Step 6 — User stories + acceptance criteria

Walk the underserved outcomes, prioritized by opportunity. For each: assemble the story (`As a [executor], I need [capability], so that [outcome]`), write acceptance criteria, assign ID `<JTBD#>.<story#>` and a 2-3 word short title. Flag if a job is producing fewer than 5 or more than 7 stories — this matches what `prd-builder`'s 2A.i confirms against; more than 7 may still be fine if the PM explicitly confirms the scope, but don't let it pass silently. Full wording in `jtbd-tactics.md` §6.

### Step 7 — Backlog (not planned)

Capture anything discussed but explicitly not going into this build, with the reason — so it doesn't get relitigated later.

### Step 8 — Final confirmation and generation

Show a consolidated summary (not a fourth gate — the three gates above already covered content validation) with all open gaps listed. Only on explicit "generate"/"export" does the skill build the JSON spec (per `scripts/README.md`) and run:

```bash
SKILL_DIR="$(dirname "$(realpath "${BASH_SOURCE[0]:-$0}")")"
python3 "$SKILL_DIR/scripts/generate_xlsx.py" <input.json> "<ProductName>-UserStories.xlsx" \
  --title "<Product Name> User Story Workbook" --author "<Author Name>"
```

Then `open` the generated file so the user can see it.

## Validating a JTBD with the user — non-negotiable

This is the PM's explicit requirement for this skill, not an optional nicety:

- **One question at a time, echo back, confirm** — never batch.
- **Run the litmus test on every core functional job**, including ones inherited from an existing sheet.
- **Never silently rewrite a failed job.** Challenge it out loud and offer the three outs (adopt restatement / keep both with capability line beneath / tell me my read is wrong) every time.
- **Never silently rename or renumber an inherited JTBD.** Preserve the original as `Capability line (as socialized)`.
- **The three 🚦 gates are hard stops.** Approval of gate N is the trigger to begin the work that follows it — not a rhetorical question you answer for the PM.

See `references/jtbd-tactics.md` §7 for the full discipline.

## Handback to a calling skill

If this skill was invoked by another skill (e.g. `prd-builder` at Section 2A.g) rather than run standalone, end the flow by returning the three artifacts specified in `references/handback-contract.md`: the generated workbook path, the JSON it was built from, and a markdown summary block sized to paste into the calling document. Do not skip the 🚦 gates just because a calling skill is waiting — the validation discipline applies regardless of who invoked the flow.

If run standalone, Step 8's file generation is the end of the flow — no handback needed.

## Capital One context

The user is a Lead Product Manager at Capital One Retail Bank (MarTech Zero-1). "LOB" = Line of Business. "OKR" = Objectives & Key Results. Use these acronyms naturally if the user uses them. The workbook is meant to live in Google Sheets for collaborative editing after handoff — offer to save it there per the same Drive-detection pattern other skills use, and mention that dropdowns survive the conversion but `IMPORTRANGE`-based cross-checks don't.

## What NOT to do

- **Don't teach the framework before asking the questions.** Ask in plain language, then map the PM's words onto JTBD structure and show them the result.
- **Don't accept a feature or task flow as a core functional job**, and don't silently rewrite one either. Run the litmus test, show your restatement, and let the PM choose.
- **Don't silently rename or renumber a JTBD the org has already aligned on.** Preserve the original as the capability line so the team can still find their row.
- **Don't cram the job story and the canonical Ulwick job statement into one field.** Capture both, score against the Ulwick line only.
- **Don't build persona cards.** Use the segment description (situation, functional/emotional job, underserved/overserved read) instead. Redirect if the PM offers demographics.
- **Don't invent outcome statements, importance scores, or satisfaction scores.** Ask, then fall back to labeled qualitative estimates, then log the gap.
- **Don't hand-compute or eyeball an opportunity score in conversation.** Only the workbook generator computes it, and only from real survey percentages.
- **Don't put the full 50-150 outcome statement set anywhere but the workbook.** If this skill's handback feeds a document, only the top underserved outcomes go in it.
- **Don't collapse the Job Map into a UX journey.** They're different artifacts.
- **Don't advance past a 🚦 gate without explicit approval.** Silence or an ambiguous reply is not approval — ask again plainly.
- **Don't generate the workbook until the user explicitly says so.** Building the content first is the value; file generation is the last step.
- **Don't run `pip install` for openpyxl or anything else.** The sandbox blocks pypi; the generator is pure stdlib by design.

## Tracking progress

Use TaskCreate / TaskUpdate with one task per step:
1. Intake — what the PM already has
2. Segment description
3. Core functional job + litmus test (Gate 1)
4. Job map (Gate 2)
5. Outcome statements
6. Opportunity scoring (Gate 3)
7. User stories + acceptance criteria
8. Backlog (not planned)
9. Generate workbook (+ handback, if invoked by another skill)
