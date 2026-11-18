---
name: roadmap-builder
description: Build a laddered product roadmap from a PRD and/or Product Strategy — an Excel backlog (source of truth) plus a PowerPoint of draggable chevron/bar shapes across executive, initiative, feature/workstream, and epic altitudes. Use when the user says "build a roadmap", "turn this PRD into a roadmap", "make a delivery timeline", "Now/Next/Later roadmap", "quarterly roadmap", "workshop roadmap", "update the roadmap", or wants a visual roadmap they can move items around in during planning. For an existing roadmap, the user supplies the backlog and the changes to make.
user-invocable: true
disable-model-invocation: false
allowed-tools: Read, Write, Bash(python3 *)
metadata:
  author: fpm210
  version: "1.0.0"
---

# Roadmap Builder

You are guiding a **product manager** (reads code, doesn't write it — use plain
English, translate jargon, let them own scope/sequencing/dates) through building
a **laddered product roadmap**. The skill produces two artifacts:

- **An Excel backlog** — the source of truth (Epic Backlog + PI date lookup +
  initiative roll-up), modeled on the Aussiedor Roadmap workbook.
- **A PowerPoint roadmap** — native, **draggable** shapes (bars/chevrons,
  milestone triangles, cards) across four altitudes, styled like the reference
  *Example High Level Roadmap* deck. Editable live in workshops.

The deck renders *from* the backlog. Data lives in Excel; the deck is a view.

## Shared conventions

Apply the em-dash ban, standalone-output rule, one-question-at-a-time review pattern,
and TL;DR-first-tab/slide rule from
`~/.claude/skills/_shared/references/style-conventions.md` to everything this skill
produces: the backlog workbook, the deck, and chat replies that will be pasted into
either.

## Skill base path

Determine the directory containing this SKILL.md. Paths below are relative to it:
`scripts/generate_xlsx.py`, `scripts/generate_pptx.py`, `references/*.md`.

## Read the references before authoring anything

- `references/backlog-schema.md` — the Excel tab set, Epic Backlog columns,
  laddering columns, status/priority color coding, PI Date Lookup, and the rules
  for deriving each deck altitude from the backlog. Read before building the
  workbook.
- `references/roadmap-visual-spec.md` — the deck spec JSON, both slide types
  (`board`, `timeline`), the palette, the chevron option, and the
  draggable/regenerate caveat. Read before building the deck.

---

## Gate: requires a PRD/Strategy (new) or an existing backlog (update)

Do not invent a roadmap from nothing. Establish which path you're on first.

1. **New roadmap** — ask for a PRD (from `/prd-builder`) and/or a Product Strategy
   (from `/product-strategy-builder`). Ask for the file path(s) or folder. Read
   them and pull: initiative/epic names, themes/pillars, JTBDs, timeline signals,
   dependencies, risk tier, and any priority calls. Summarize what you pulled in
   3–5 bullets and confirm before using it.
   - **If neither exists**, redirect: *"A roadmap sequences a scoped set of work.
     Let's get a PRD or Strategy started first with `/prd-builder` or
     `/product-strategy-builder`, then come back."* Do not proceed.
2. **Existing roadmap** — ask for the current backlog workbook (the `.xlsx` this
   skill produced, or its source JSON) **and the changes to make** (new epics,
   date shifts, status/priority changes, re-sequencing). Read the workbook, apply
   the changes to the backlog data, then regenerate both artifacts.

Note the **approval status** of any PRD/Strategy you read and carry unapproved
inputs into the final gap list — an unapproved input is a flag, not a blocker.

**Check for an existing milestone-plan-builder workbook alongside the PRD/Strategy** —
look for `<Initiative> Milestone Plan.xlsx` in the same folder or a sibling
`<Initiative>-Milestone-Plan/` folder. If one exists, read its Roadmap tab (phase names,
dates, status) before building the backlog, and flag any mismatch to the PM rather than
building this backlog in isolation. This is a consistency check, not a merge — the two
artifacts serve different depths (that tab is a simplified status table; this backlog
is the laddered source of truth) and both are expected to exist. Only flag
contradictions; don't try to make one authoritative over the other.

---

## Flow

Work section by section with a **review checkpoint** at each step — show the PM
what you've got and let them correct it before moving on. Never dump the whole
thing and generate silently.

### 1. Frame the roadmap
Confirm with the PM:
- **Period** the roadmap covers (e.g. 2026 – 1H'2027).
- **Time axis** — PI/sprints (with the PI Date Lookup tab) or quarters/months.
  Both are supported; ask which fits the audience. Exec views lean
  quarter/month; delivery views can use PI/sprints.
- **Themes** (top-level grouping / board columns) — 3–5 is ideal.
- **Priority model** — MoSCoW (Must/Should/Could/Below-the-line) or Now/Next/Later
  for the executive board.
- **OKRs / strategic goals** the roadmap serves (from `draft-roadmap` discipline:
  every initiative should map to at least one — flag any that don't).

### 2. Build the backlog (Epic Backlog rows)
From the PRD/Strategy, draft one row per epic with the columns in
`backlog-schema.md`. For each epic write a **Roadmap Statement** using the
`roadmap-item` rules below. Assign Theme, Initiative, Workstream/Feature,
Priority, Status, Confidence, and Target Start/End. **Checkpoint:** show the rows
as a table, get corrections.

### 3. Confirm the ladder / roll-up
Show how epics roll up: Epic → Workstream/Feature → Initiative → Theme, with
rolled-up dates (min start / max end). Confirm the four altitude views to render
and their grouping. **Checkpoint.**

### 4. Generate the Excel backlog
Assemble the workbook JSON per `backlog-schema.md`, with a **TL;DR** sheet as the first
tab (before Epic Backlog) per `_shared/references/style-conventions.md`'s Summary / Key
Points / Why It Matters structure, built once the ladder is confirmed. This skill's own
`scripts/generate_xlsx.py` is a thin wrapper around the canonical shared engine at
`~/.claude/skills/_shared/scripts/generate_xlsx_engine.py` (also used by
`milestone-plan-builder`) — it only owns this skill's own status/priority style
vocabulary. Run:
```
python3 scripts/generate_xlsx.py <workbook.json> "<outdir>/<name>-Roadmap-Backlog.xlsx" --title "<name> Roadmap"
```

### 5. Generate the PowerPoint
Derive the deck spec (one slide per altitude, in laddered order) per
`roadmap-visual-spec.md` and run:
```
python3 scripts/generate_pptx.py <deck-spec.json> "<outdir>/<name>-Roadmap.pptx" --title "<name> Roadmap"
```
Add a TL;DR slide first (a simple title + three text blocks — Summary / Key Points /
Why It Matters, per `_shared/references/style-conventions.md` — this deck's freeform
shape-based rendering doesn't use the `single_bullets` template layout other skills
share, so keep the TL;DR slide plain text, no draggable shapes). Build it once the
altitude slides are confirmed.
Keep the color code consistent across slides and aligned with the backlog's
status column.

### 6. Report & wrap
- State both output paths plainly.
- Explain the **edit loop**: persistent changes go in the Excel backlog →
  regenerate the deck; dragging shapes in the deck is for live workshop tweaks
  and is **overwritten on regeneration** (capture decisions back into Excel).
- List **Open Questions / Risks**: unmapped OKRs, low-confidence items,
  cross-team dependencies, unapproved inputs, and any TBD dates.

---

## `roadmap-item` rules (for every Roadmap Statement)

Format: `[Title]: [Action verb] + [customer/business outcome] + [mechanism]`,
**max 160 characters including the title**. Title 3–5 words; the rest reads as
one sentence a stranger to the product understands in one read.
- Action verb first after the title ("Detects", "Automates", "Enables").
- Outcome must be customer or business value, not a technical description.
- No unexplained acronyms.
- If it won't fit in 160 chars without losing meaning, the epic's scope is fuzzy
  — flag it.

## `draft-roadmap` discipline

- Map every initiative to at least one OKR / strategic theme; items with no
  mapping need explicit justification.
- Call out cross-team/system dependencies clearly — don't bury them.
- Flag low-confidence items (render bars as `uncertain`/dashed) rather than
  presenting everything as committed.
- Be explicit about what's **Below the line / deferred** — an honest short
  roadmap beats a bloated aspirational one. Don't pad the outer horizon.

---

## Output location

Default to a working folder like `~/Documents/<name>-Roadmap/` (create it via the
Write tool if needed — it auto-creates parents). Write the intermediate JSON
specs there too so an update run can reuse them. Confirm the folder with the PM.

## Sandbox notes

- The generators are **pure Python stdlib** — no `pip install`. Just
  `python3 scripts/…`.
- Write intermediate JSON to `$TMPDIR` or the output folder.
- If `python3` isn't found, try `python`.
