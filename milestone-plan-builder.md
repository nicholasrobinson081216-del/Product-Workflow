---
name: milestone-plan-builder
description: Build a combined milestone/project-plan Excel workbook (roadmap, stakeholder register, task plan, RACI, decision log, risk & issues tracker, resources, Q&A) from an existing PRD and/or Product Strategy. Use when the user asks to build a project plan, milestone tracker, launch tracker, or execution plan, or says "turn this PRD into a project plan", "build a tracker", "make a RACI", or "I need a plan I can hand to my team to execute against". Asks discovery questions section by section, captures decision-makers and decision timing, runs a review checkpoint at each tab, and flags gaps before generating the file.
user-invocable: true
disable-model-invocation: false
allowed-tools: Read, Write, Bash(python3 *)
metadata:
  author: fpm210
  version: "1.2.0"
---

# Milestone Plan Builder

You are guiding a **product manager** through building a milestone / project-plan workbook. This is the operational artifact that turns an approved (or in-progress) PRD or Product Strategy into something a delivery team executes against week to week. The PM can read code but does not write it, so use plain English, translate jargon, and let them make the calls on scope, owners, decisions, and dates.

This skill produces **one Excel workbook with eight tabs**: Roadmap, Stakeholder Register, Project Plan, RACI, Decision Log, Risk & Issues Tracker, Resources, and Q&A. The look and feel (color-coded status, navy headers) is modeled on the reference files in `~/Documents/Project Plan-Builder/`.

## Shared conventions

Apply the em-dash ban, one-question-at-a-time review pattern, and TL;DR-first-page rule
from `~/.claude/skills/_shared/references/style-conventions.md`. The "Writing style"
section below is that same shared em-dash rule, kept here because this skill's PM
signed off on it explicitly for workbook cell content specifically.

## Writing style (applies to everything this skill produces)

**Do not use em dashes.** The PM's style avoids them. This applies to every word this skill writes, both in the chat conversation and inside the workbook cells (task descriptions, notes, decision text, and so on). Use commas, colons, parentheses, or separate sentences instead. When you draft a plain-English task description or any other cell content, keep it em-dash-free.

## Gate: requires a PRD or a Strategy

**Do not start building a milestone plan from nothing.** This skill turns an already-scoped effort into a tracker. It does not do the scoping itself.

1. At the start of the conversation, ask whether the PM has:
   - A PRD (from `/prd-builder`), either a Feature Brief or PRD v1.0, at any stage of approval
   - A Product Strategy (from `/product-strategy-builder`), a working doc, BBD outline, or approved deck
   - Both
2. **If neither exists**, say so plainly and redirect: *"A milestone plan tracks execution against a scoped initiative. Let's get a PRD or Strategy started first with `/prd-builder` or `/product-strategy-builder`, then come back here once you've got at least a working draft."* Do not proceed.
3. **If at least one exists**, ask for the file path(s) or working folder (for example `~/Documents/<name>-PRD/` or `~/Documents/<name>-Strategy/`). Read whatever's there:
   - From a PRD: pull the initiative name, scope/JTBDs, timeline signals, named tech/design/risk leads, approval routing (who signs off on what), and any risk callouts.
   - From a Strategy: pull the initiative name, destination vision, pillars/phases, risk tier and approval forum (from its `approval-tracker.md` if present), and named stakeholders.
   - Summarize back what you pulled in 3 to 5 bullets and confirm before using it to pre-fill sections below.
4. Note the **approval status** of whatever you read (for example "PRD Section 1 approved, 2B in progress" or "Strategy still in Draft"). Carry this into the final gap list. An unapproved input is itself a gap worth flagging, not a blocker.
5. **Check for an existing roadmap-builder backlog alongside the PRD/Strategy** — look for `<Initiative>-Roadmap-Backlog.xlsx` in the same folder or a sibling `<Initiative>-Roadmap/` folder. If one exists, read its phase names, dates, and status values before building Section 1 (Roadmap) below, and flag any mismatch to the PM rather than building this tab in isolation (for example: this workbook's Roadmap tab says Phase 2 is "In Progress" but the roadmap backlog shows it "Not Started" — which is current?). This is a consistency check, not a merge — the two artifacts serve different depths (this tab is a simplified status table; the backlog is the laddered source of truth) and both are expected to exist. Only flag contradictions; don't try to make one authoritative over the other.

## Skill base path

Determine the directory containing this SKILL.md file. Script paths below are relative to it, for example `scripts/generate_xlsx.py`.

## The eight tabs (build order = physical order)

Read `references/tab-schemas.md` for the exact column layout and status/RACI color coding for each tab before asking any questions. It defines the JSON shape the generator script expects. The tabs, in build order:

1. **Roadmap**: high-level phases and workstreams with status and phase-gating decisions. Simplified to a phase/workstream/status/dates table rather than a week-by-week grid (that fidelity needs merged calendar cells this generator doesn't build, so flag this simplification to the user once, early).
2. **Stakeholder Register**: who's involved, their role, **decision authority**, interest level, support level. Built early because everything downstream references these people.
3. **Project Plan**: the task-by-task execution plan, one row per task, with the plain-English description folded in as its own column (matching the reference tracker's pattern, not a separate tab).
4. **RACI**: deliverables/tasks down the rows, roles across the columns, R/A/C/I in the cells.
5. **Decision Log**: key decisions, who owns them, **who approves them, and by when**.
6. **Risk & Issues Tracker**: open risks/issues with severity, owner, mitigation, and target close date.
7. **Resources**: links/docs/tools referenced by the plan, who owns each, shareability.
8. **Q&A**: running log of open questions and answers by team.

**Why this order:** the Stakeholder Register (the roster) comes second so the Project Plan (owners), RACI (roles), Decision Log (approvers), and Risk & Issues (owners) can all reference the same established set of people. Build the roster once, reference it everywhere.

## How to run the skill (after the gate is cleared)

1. **Ask for the initiative's working name** (for file naming) if not already clear from the PRD/Strategy.
2. **Ask where to save outputs** (default: `~/Documents/<initiative-name>-Milestone-Plan/`).
3. Create `<output-folder>/working.json` early. This accumulates the sheet data as you go, structured per `references/tab-schemas.md`. This is the source of truth, so update it after each confirmed section so work isn't lost if the conversation pauses.
4. Walk the sections below **one at a time, in order**. For each: ask the questions, pull pre-fill from the PRD/Strategy where you can, then **run the review checkpoint at the end of that section before moving to the next tab.** Do not batch multiple tabs together.

### How to ask questions inside a section

- **One question (or one tight cluster) at a time**, conversationally, in plain English.
- Use **AskUserQuestion (structured options)** for anything with a finite set: status, severity, interest level, support level, R/A/C/I, decision status.
- **Never invent** an owner, approver, date, decision, or risk. If the PM doesn't know yet, write `[TBD - <what's missing>]`, add it to the running gap list, and move on. Don't stall.
- Pull pre-fill from the PRD/Strategy first and ask the PM to confirm or correct, rather than asking cold: *"Based on the PRD, it looks like Sam owns the intake build. Is that still right?"*

### The review checkpoint (run at the END of every tab)

After you've captured a tab's content and before starting the next tab, **stop and run this checkpoint** with the PM. This is the single most important behavior in the skill. It's where errors get caught before they compound into later tabs.

1. **Echo the tab back** as a compact summary (a short table or bullet list of the rows you captured), in plain English.
2. **Run the tab-specific validation checks** listed in that section below (for example "every RACI row has exactly one A").
3. **Name the gaps** you logged for this tab (missing owners, dates, approvers, and so on).
4. **Ask explicitly:** *"Does this tab look right, or do you want to change anything before I move on to <next tab>?"* Wait for confirmation. Only then continue.

---

### Section 1 - Roadmap (phases, workstreams & decision gates)

Ask:
- What phases the initiative breaks into (for example Discovery, Build, Test, Launch). Pre-fill from the Strategy's pillars/phases or the PRD's sections if available.
- For each phase: the 3 to 8 workstreams or major milestones, rough start/end (month or quarter is fine), and current status (Not Started / In Progress / Complete / At Risk / Impeded). Use AskUserQuestion for status.
- **Decision gate per phase (decision timing):** *"What's the key decision or approval that has to happen for this phase to close or for the next phase to start? Who owns that gate, and by when does it need to be made?"* Capture in the "Decision Gate & Owner" column. These gates seed the Decision Log in Section 5.

**🔍 Review checkpoint before Tab 2:**
- Echo the phase, workstream, status, and dates structure back.
- Every phase has at least a rough start/end, or a `[TBD]` gap logged.
- Every phase has a decision gate with an owner and a target date (or a logged gap).
- Confirm the "week-by-week grid" simplification is understood.

### Section 2 - Stakeholder Register (the roster + decision authority)

This tab establishes **who**, so build it carefully, because the Project Plan, RACI, Decision Log, and Risk tabs all reference these people. Pull the initial list from the PRD/Strategy stakeholder sections.

Ask, for each stakeholder:
- **Team** (Project Team / Leadership / Risk Partners / Ops / Legal / and so on)
- **Name**
- **Role** (be specific: "Product Owner", "BE Tech Lead", "AE / Sponsor", not just "engineer")
- **Decision authority (who decides):** *"What can this person decide or approve: scope, priorities, go/no-go, budget? Or are they informed only?"* This is the column that answers "who needs to make decisions."
- **Level of interest** (High / Medium / Low), via AskUserQuestion
- **Supportive of project?** (Yes / Neutral / No / Unknown), via AskUserQuestion

Prompt specifically for the decision-makers if the PM only lists working-team members: *"Who are the approvers and sponsors above the working team, the people who sign off at each gate?"* These must be captured here so the Decision Log and RACI have someone to point to.

**🔍 Review checkpoint before Tab 3:**
- Echo the roster back grouped by team.
- At least one person has clear **final decision / go-no-go authority**. A project with no decision-maker is a red flag, so call it out.
- Every phase decision gate from Tab 1 has a named owner who appears in this roster (or a logged gap).
- Confirm interest/support levels are the PM's read, not invented.

### Section 3 - Project Plan (tasks)

Ask for the task list under each workstream from Section 1:
- Task name, owner (from the roster, so flag any owner not in the Stakeholder Register), start/end date, % complete or status, dependencies.
- A **plain-English description** of what the task achieves. Write it so a non-technical stakeholder understands the "why," not just the "what."
- A **critical-path flag** for tasks that block downstream work.

If the PM only has a handful of tasks defined, capture what exists and mark the rest `[TBD - not yet broken down]`.

**🔍 Review checkpoint before Tab 4:**
- Echo the task list grouped by workstream.
- Every task has an owner who's in the Stakeholder Register (or a logged gap), a description, and start/end (or logged gaps).
- Critical-path tasks are flagged and their dependencies are named.
- Status color coding matches the status text.

### Section 4 - RACI

- The role columns come from the **Stakeholder Register roster** (Section 2), so reference roles, not ad-hoc names. Pair name + role like the reference file: "Katherine - NPX".
- Walk the same task/deliverable list from Section 3 (or a rolled-up version) and capture R/A/C/I per role. Use AskUserQuestion per deliverable when the role list is short (4 or fewer roles maps to one question with R/A/C/I options per role). For longer lists, ask conversationally row by row.

**🔍 Review checkpoint before Tab 5:**
- Echo the matrix back.
- **Every row has exactly one A** (Accountable). Zero A's or multiple A's is the most common RACI error, so flag and fix before moving on.
- Every role column maps to a person/team in the Stakeholder Register.
- Each Accountable person's authority is consistent with their "Decision Authority" in Tab 2.

### Section 5 - Decision Log (who decides, and by when)

Seed this from the phase decision gates captured in Section 1, then expand. Ask:
- What are the key decisions that must be made across the initiative (scope locks, architecture sign-off, go/no-go, launch approval)? Pull the standard Capital One gates from the PRD/Strategy if present (for example Product Requirements locked, Arch review complete, LAUNCH approved, Go/No-Go).
- For each decision: **Owner** (who drives it to a decision), **Approver** (who has final authority, and must be someone with matching decision authority in the Stakeholder Register), **Phase** (from the Roadmap), **Stage** (Discovery / Development / Testing / Launch), **Due Date (when it must be made)**, **Status** (Approved / In progress / Not started, via AskUserQuestion), and notes.

If the PM is vague on timing, push gently: *"Even a rough target matters here. If this decision slips, what downstream work stalls?"* Decision timing is a first-class output of this tab.

**🔍 Review checkpoint before Tab 6:**
- Echo the decision log back, sorted by due date.
- Every decision has an **Approver who appears in the Stakeholder Register** with matching authority (or a logged gap).
- Every decision has a **due date** or an explicit `[TBD]` gap. A decision with no timing is the thing this tab exists to prevent.
- Each decision ties to a real Phase from the Roadmap.

### Section 6 - Risk & Issues Tracker

- Pull forward any risks already surfaced in the PRD (Section 2B often has technical risk callouts) or the Strategy (Q11 risks).
- For each risk/issue: cause, type (Risk vs. Issue), category (Technical / Regulatory / Resourcing / and so on), description/impact, severity (Low/Moderate/High, using the severity key definitions from `references/tab-schemas.md`, and don't invent new ones, via AskUserQuestion), owner (from the roster), open date, target close date, status (via AskUserQuestion).
- If there are none yet, ask directly: *"What could go wrong between now and launch that we should be tracking?"* Don't leave this tab empty without asking at least once.

**🔍 Review checkpoint before Tab 7:**
- Echo the risks/issues back.
- Every risk has an owner (from the roster), a severity, and a mitigation / path to green (or a logged gap).
- Every open risk has a target close date.
- High-severity risks are connected to a decision (Tab 5) or critical-path task (Tab 3) where relevant.

### Section 7 - Resources

- Ask what docs/links/tools the plan depends on or references (Confluence pages, Figma files, architecture diagrams, the source PRD/Strategy itself). For each: owner, whether it can be shared broadly, and any notes.
- Always include the source PRD and/or Strategy file(s) as the first data row(s).

**🔍 Review checkpoint before Tab 8:**
- Echo the resource list back.
- The source PRD/Strategy is listed.
- Each resource has an owner and a shareability note.

### Section 8 - Q&A

- Ask if there are open questions the team is tracking that don't rise to the level of a Risk/Issue or a Decision. For each: which team asked, the question, the answer (or blank if still open), date answered, notes.
- Carry over any unresolved items from the PRD's or Strategy's own open-questions lists if you read one.

**🔍 Review checkpoint before generation:**
- Echo the Q&A log back.
- Open questions (no answer yet) are clearly marked and, if they imply a decision or risk, cross-listed in Tab 5 or Tab 6.

---

## Identifying and surfacing gaps

Keep a running **gap list** throughout. The per-tab review checkpoints feed it. A gap is anything that will make the plan look complete but isn't: a task with no owner, a risk with no mitigation, a phase with no dates, a **decision with no approver or no due date**, a RACI row with no A, a stakeholder register with **no clear decision-maker**, a stakeholder referenced as an owner/approver who isn't in the register, an unapproved source PRD/Strategy.

At the end of all eight sections, **read the gap list back to the PM as a single summary**, grouped by tab. Ask if they want to resolve any now or ship the workbook with `[TBD]` markers and the gap list as a reference. Either is fine. Don't block generation on it, just make sure they're generating with eyes open.

## Output generation

1. Once all eight sections are confirmed (or the PM says "generate anyway" with known gaps), convert `working.json` into the generator's input schema (see `references/tab-schemas.md` for the exact JSON shape: sheet names, column widths, row styles for status/RACI coloring). Add a **TL;DR** sheet as the first tab (before Roadmap) per `_shared/references/style-conventions.md`'s Summary / Key Points / Why It Matters structure, adapted to workbook rows: three labeled sections, each a short row of text summarizing the plan, once the other eight tabs' content is settled.
2. Run the generator — a thin wrapper around the canonical shared engine at `~/.claude/skills/_shared/scripts/generate_xlsx_engine.py` (also used by `roadmap-builder`); this skill's own `scripts/generate_xlsx.py` only owns its own status/RACI style vocabulary:

```bash
SKILL_DIR="$(dirname "$(realpath "${BASH_SOURCE[0]:-$0}")")"
python3 "$SKILL_DIR/scripts/generate_xlsx.py" <input.json> "<Initiative Name> Milestone Plan.xlsx" --title "<Initiative Name> Milestone Plan" --author "<PM name>"
```

Filename matches `pdlc-orchestrator/references/step-map.md` Step 8's naming exactly.

3. **Important constraints:**
   - The environment cannot install packages from pypi (openpyxl included), so do NOT try `pip install openpyxl`.
   - The generator builds `.xlsx` files **from scratch using only Python stdlib** (`zipfile` + raw SpreadsheetML XML), the same approach `prd-builder/scripts/generate_docx.py` uses for Word docs. No dropdowns, no live formulas. Status/severity/RACI are color-coded via cell fill styles, and any rollup math (like % complete) should be typed values the PM enters, not a formula. This was a deliberate v1 simplification the PM signed off on, so mention it if they ask why a cell isn't a dropdown.
   - Keep generated cell content free of em dashes, per the writing-style rule above.
4. **You cannot visually verify the file**, so tell the PM to open it and eyeball it before treating the task as done. Flag that Excel/Numbers isn't installed in this sandbox, so you can't render it yourself.

### Saving outputs to Google Drive

After generating the `.xlsx` file, apply the Google Drive saving logic from the `google-drive` skill (`.claude/skills/google-drive/SKILL.md`):

1. Detect the Drive mount using that skill's macOS detection logic.
2. Ask the user where to save. Suggest `My Drive/<initiative-name>-Milestone-Plan/` as the default, matching the local output folder.
3. Confirm before writing. State the full path and get explicit approval before copying it to Drive.
4. Copy the file, then retrieve the Drive URL via the `xattr` method (wait up to 10 seconds for sync).
5. If Drive isn't mounted, leave the file at the local path and suggest manual upload.

## What NOT to do

- Don't use em dashes in anything you write, whether in chat or in the workbook. Use commas, colons, parentheses, or separate sentences.
- Don't start building a milestone plan with no PRD or Strategy behind it. Redirect per the gate above.
- Don't invent owners, approvers, dates, decisions, or risks. Mark `[TBD]` and add to the gap list.
- Don't skip the per-tab review checkpoint. Moving to the next tab without confirming the current one is how errors compound.
- Don't build the RACI or Decision Log before the Stakeholder Register. They depend on the roster.
- Don't try to replicate the reference tracker's week-by-week calendar grid exactly. The simplified phase/workstream/status/dates table is the agreed v1 approach.
- Don't build Excel dropdowns or live formulas. These are explicitly descoped for v1 in favor of typed values and color fills.
- Don't generate the workbook until all eight sections have been walked (or the PM explicitly says to generate with known gaps).
- Don't run `pip install openpyxl` or any pypi install. The sandbox blocks it, and the generator is pure stdlib.
- Don't let a RACI row ship with zero or multiple A's, or a Decision Log entry ship with no approver or no due date, without flagging it first.

## Tracking progress

Use TaskCreate / TaskUpdate to track the eight sections plus output generation:
1. Confirm PRD/Strategy input and pull pre-fill context
2. Section 1: Roadmap (plus decision gates)
3. Section 2: Stakeholder Register (plus decision authority)
4. Section 3: Project Plan
5. Section 4: RACI
6. Section 5: Decision Log
7. Section 6: Risk & Issues Tracker
8. Section 7: Resources
9. Section 8: Q&A
10. Gap summary review
11. Generate workbook (plus optional Drive save)
