---
name: presentation-builder
description: "Build a fully designed presentation using Capital One's Deck Style Template. Searches the Slide Library catalog to recommend proven slide structures, then generates a real .pptx file by grafting new slides onto the Deck Style Template so every slide inherits its exact backgrounds, fonts, and colors. Use when the user says 'build my presentation', 'turn this outline into a deck', 'pick slides for my deck', 'recommend slides', 'match slides to my outline', 'design my deck', 'create my PowerPoint', 'make my deck', or 'take my BBD outline and build it out'."
user-invocable: true
disable-model-invocation: false
allowed-tools: Read, Write, Bash
metadata:
  author: fpm210
  version: "3.0.0"
  category: strategy
---

# Presentation Builder

## Overview

This skill transforms a Blue Box Deck (BBD) outline — or any structured deck brief — into a **complete, ready-to-open PowerPoint file** by:

1. Matching each outline point to one of the **11 approved slide layouts** from `Deck Style Template.pptx`
2. Curating the full deck for **visual variety** — no two consecutive slides use the same layout
3. **Generating a real `.pptx` file** by grafting new slides directly onto the Deck Style Template, so every slide automatically inherits the template's exact backgrounds, fonts, and colors — nothing is hand-picked
4. **Saving it directly to Google Drive** so it's ready to open in PowerPoint or Google Slides

---

## Source Files (Reference During Execution)

## Skill Base Path

Determine the directory where this skill is installed (the directory containing this SKILL.md file). This skill has no scripts of its own — `build_template_deck.py` is the shared canonical copy at `~/.claude/skills/_shared/scripts/`, not a per-skill path.

| File | Location | Purpose |
|------|----------|---------|
| `Deck Style Template.pptx` | `~/Documents/Deck Style Template.pptx` | **The only source of visual styling.** Every output slide grafts onto one of this file's own slideLayouts — never invent colors, fonts, or positions outside of it. |
| `build_template_deck.py` | `~/.claude/skills/_shared/scripts/` (shared with `summary-builder`) | Builds the output `.pptx` by copying the template and swapping in new slides that reference the template's own layouts |
| `Slide Library.pptx` / `Slide Library.docx` | `~/Documents/Strategy Deck Builder/` | Reference only, for *content/structure ideas* (what goes on a timeline slide vs. a framework slide) — never copy their visual styling, colors, or fonts. Map their structure onto one of the 11 approved layouts below. |
| `strategy-deck-builder` skill | `.claude/skills/strategy-deck-builder/` | BBD methodology (upstream skill — invoke if outline needs building first) |

## Shared conventions

Apply the em-dash ban, standalone-output rule, word diet, and v2 "Card" house style from
`~/.claude/skills/_shared/references/style-conventions.md` — the House Style section
below is that same convention, kept here only because it's specific to how it maps onto
this skill's 11 layout keys.

---

## The Deck Style Template Is the Only Source of Styling

**Non-negotiable rule:** every slide in the output must use one of the 11 approved layouts below, and every placeholder shape must be left with an empty `<p:spPr/>` so PowerPoint inherits its position, fill, font, and bullet style from the template's own slideLayout/master/theme. Never hardcode a color, font name, or position — if a slide needs something the template's placeholders don't offer, pick the closest approved layout rather than inventing new styling.

### The 11 Approved Layouts

These are the only layouts available — they come directly from the 16 example slides in `Deck Style Template.pptx` (some layouts repeat with different label counts, collapsed here to 11 distinct shapes):

| Layout key | Use for | Placeholder roles |
|---|---|---|
| `cover` | Deck opener | `title`, `subtitle` |
| `section_divider` | Section break (dark background, title only) | `title` |
| `single_bullets` | Standard bulleted content slide | `title`, `body` (bulleted list), `footnote` |
| `chart_and_text` | A chart/visual on one side, key learnings on the other | `title`, `left_label`, `right_label`, `right_body`, `footnote` |
| `two_column` | Side-by-side comparison, before/after, pro/con | `title`, `col_labels` (2), `col_bodies` (2) |
| `three_column` | Three-pillar framework, three options | `title`, `col_labels` (3), `col_bodies` (3) |
| `four_column` | Four-option comparison, four-pillar framework | `title`, `col_labels` (4), `col_bodies` (4) |
| `five_column` | Five-category breakdown, KPI snapshot | `title`, `col_labels` (5), `col_bodies` (5) |
| `vertical_two` | Two-row breakdown (stacked, not side-by-side) | `title`, `row_labels` (2), `row_bodies` (2) |
| `vertical_three` | Three-row breakdown | `title`, `row_labels` (3), `row_bodies` (3) |
| `vertical_four` | Four-row breakdown | `title`, `row_labels` (4), `row_bodies` (4) |

Every layout except `cover` and `section_divider` supports a `footnote` role for source/date citations.

### Content Need → Layout Key (quick lookup)

| Content Need | Layout key |
|---|---|
| Cover page | `cover` |
| Section break | `section_divider` |
| Key takeaways / standard bullets | `single_bullets` |
| Data visual + narrative | `chart_and_text` |
| Comparison, before/after, pro/con | `two_column` |
| Framework / 3 pillars / 3 options | `three_column` |
| 4-option comparison / 4-pillar framework | `four_column` |
| 5-category breakdown / KPI snapshot | `five_column` |
| Stacked (not side-by-side) 2/3/4-part breakdown | `vertical_two` / `vertical_three` / `vertical_four` |
| Timeline, agenda, executive summary, next steps | Map onto the closest column/row layout above — e.g. a 4-phase timeline → `four_column` with phase names as labels and dates+details as bodies |

### Ambiguous Slide Type Choices

When content could fit more than one layout, ask rather than guess:
- **Column count is close (e.g. 3 vs. 4 items):** "This has 4 points — should I use the four-column layout, or trim to the 3 most important for the three-column layout?"
- **Side-by-side vs. stacked:** "Should this compare side-by-side (columns) or read top-to-bottom (stacked rows)?"

---

## House Style — v2 "Card" Look (layered on the Deck Style Template)

The template supplies every background, font, and theme color — never hardcode any of those. These are **content and formatting conventions applied on top**, so decks match the approved v2 card style:

- **Column/row labels in Title Case**, not ALL CAPS — "Why Now", not "WHY NOW".
- **Bold the one key number, date, or delta per bullet** by wrapping it in `**...**` — e.g. `Saves **~$4.5M/year**` or `Expires **May 30, 2027**`. Only that span goes bold; the template's font and color still apply. This is the "one detail per page that matters most" made visible — bold sparingly.
- **Phased or multi-part columns** use the sub-labeled body pattern — pass a column body as `[["Phase 1 — Infrastructure", ["bullet", …]], ["Phase 2 — Journey", […]]]` so each sub-header renders bold above its bullets. A multi-phase roadmap can also map to `four_column`/`five_column` with phase names as labels.
- **Eyebrow / kicker (optional):** a short section label above the slide title (e.g. "Platform Strategy & Business Case"); fold it into the title text where it helps orient the reader.
- **Icon cue on each label (optional polish):** the v2 look leads each label with a small icon. True Material Icons require the card-style source deck and are a designer step; in a template-graft build, omit them or prefix a plain-text symbol that renders in the template font — What/goal `⚑` · Why-now/timing `⏱` · How/build `⚙` · Metrics/success `▲` · Risks `⚠` · Open questions `?` · Next steps `✓`.
- **Emphasize the outcomes/success column** as the visual anchor (v2 tints it light-blue). A single placeholder can't be tinted without hardcoding color, so make that column's metrics the most concrete and bold them instead.

**Reference palette & fonts** — on record for designer briefs; normal builds inherit these from the template, so don't hardcode them: Capital One blue `#0066CC` accents; slate `#0F172A` titles/labels and `#475569` body; card border `#E2E8F0`; success-card tint `#EDF5FF` with border `#D0E5FF`. Fonts: Optimist (display/body), Inter, Material Icons (glyphs).

---

## Procedure

### Step 1 — Receive the Outline

When invoked, greet the user:

> "I'm ready to build your presentation using the Deck Style Template. Please share your Blue Box Deck outline — or any structured brief with your slide-by-slide flow. I'll match each slide to one of the template's approved layouts, build the full deck as a PowerPoint file, and save it to your Google Drive.
>
> If you don't have an outline yet, I can build one first — just tell me what the deck is about."

If the user doesn't have an outline:
- Invoke the `strategy-deck-builder` skill to produce the BBD outline first
- Then return here and continue with Step 2

**If the outline is a `.docx` file** (e.g. `strategy-deck-builder`'s own export, named
`<Initiative> - BBD Outline - <YYYY-MM-DD>.docx`), read it as structured content, not
unstructured prose — that skill's export has a fixed shape:
- A title page (Deck Title as Heading 1, ATTC as a bold call-out paragraph, Audience +
  Decision Sought as plain text) — pull audience/decision sought straight from here
  instead of asking the user again.
- Per slide: a Heading 2 ("Slide N: Type"), the thesis as a bold paragraph, support
  bullets as a bulleted list, "Talking Points" as an italic labeled block, "Data Gaps"
  as a ⚑-flagged labeled block.
Map each slide's Heading-2 block directly to one layout-content brief in Step 3 — the
thesis becomes the slide title, bullets become the body/column content, and the data
gap flags carry forward as footnote candidates. Only fall back to unstructured-prose
parsing if the file doesn't match this shape (e.g. hand-typed notes, not this skill's
own export).

Also ask:
> "One quick question before I start: who's the primary audience, and what decision or action do you want them to take? This shapes which layouts will land best."

Skip this question if the `.docx` already states Audience and Decision Sought on its
title page — confirm what you read instead of asking cold.

### Step 1b — Confirm the Inputs Before Building

Before reading the outline into a layout plan, play back what you captured so the user can catch a misread early:

> "Here's what I've got before I start building:
> - **Audience:** [answer]
> - **Decision / action sought:** [answer]
> - **Outline source:** [file path or "pasted text"]
>
> Is this right, or should I adjust anything?"

Wait for the user to confirm or correct. If they correct anything, update the captured answers and replay the summary again. Only proceed to Step 2 once the user confirms.

### Step 2 — Understand the Narrative (Silent)

Read the entire outline before doing anything. Identify:
- The **ATTC** (Answer to the Case)
- The **narrative arc** — setup → proof → ask
- The **dominant content shapes** the outline calls for (data-heavy? framework? comparison? timeline?)
- The **emotional register** (pitch? status update? business case? strategy review?)

Do not output anything during this step.

### Step 3 — Match Layouts and Curate for Variety

For each slide in the outline, identify:
1. The **layout key** from the 11 approved layouts that best fits this content
2. The **placeholder content** — exact text for each role (title, labels, body bullets, footnote)

**The variety rule:** No two consecutive slides use the same layout key. Avoid three `three_column` slides in a row, or back-to-back `single_bullets` slides.

Show the user the curated plan in this format before building anything:

```
══════════════════════════════════════════════
SLIDE [N]: [Thesis from Outline]
══════════════════════════════════════════════
LAYOUT: [layout_key] — [why this layout fits AND how it paces the deck at this point]

CONTENT BRIEF:
  title: "..."
  [role]: "..." or ["bullet 1", "bullet 2", ...]
  footnote: "..." (if applicable)
```

After all slides, show the **Deck Summary Panel**:

```
Total slides: [N]
Layout distribution: [layout_key: N, ...]
Variety check: [Pass / Flag any consecutive-layout repeats]
ATTC slide: Slide [N]
```

#### Completeness Check (before presenting the plan)

- [ ] Section dividers before each major theme (3+ slides)?
- [ ] Every data/content slide has a footnote planned where the layout supports one?
- [ ] No two consecutive slides use the same layout key?
- [ ] Cover slide has deck title + subtitle (ATTC or date/presenter line)?

Then ask:
> "Does this plan look right? Any slides you'd like to swap or adjust before I build the file?"

Wait for the user to confirm or revise before proceeding to Step 4.

### Step 3b — TL;DR Slide

Right after the `cover` slide (and before any content slides from Step 3), add one
`single_bullets` slide titled "TL;DR" with `body` as sub-labeled sections per
`_shared/references/style-conventions.md`: `[["Summary", [...]], ["Key Points", [...]],
["Why It Matters", [...]]]`. Build this once the rest of the deck's content is settled,
since it summarizes what's already agreed — not before.

Determine the skill's base directory (the folder containing this SKILL.md). Write a JSON file at `$TMPDIR/deck_spec.json` with this shape:

```json
{
  "slides": [
    {"layout": "cover", "content": {"title": "...", "subtitle": "..."}},
    {"layout": "section_divider", "content": {"title": "..."}},
    {"layout": "single_bullets", "content": {"title": "...", "body": ["bullet 1", "bullet 2"], "footnote": "Source: ..., YYYY-MM-DD"}},
    {"layout": "chart_and_text", "content": {"title": "...", "left_label": "CHART LABEL", "right_label": "KEY LEARNINGS", "right_body": ["learning 1"], "footnote": "..."}},
    {"layout": "two_column", "content": {"title": "...", "col_labels": ["OPTION A", "OPTION B"], "col_bodies": [["a1", "a2"], ["b1", "b2"]], "footnote": "..."}},
    {"layout": "three_column", "content": {"title": "...", "col_labels": ["ONE", "TWO", "THREE"], "col_bodies": [["..."], ["..."], ["..."]], "footnote": "..."}},
    {"layout": "vertical_three", "content": {"title": "...", "row_labels": ["PHASE 1", "PHASE 2", "PHASE 3"], "row_bodies": [["..."], ["..."], ["..."]], "footnote": "..."}}
  ]
}
```

Rules for the spec:
- `layout` must be one of the 11 keys from the table above — never invent a new one
- `col_labels`/`col_bodies` and `row_labels`/`row_bodies` arrays must match the layout's supported count exactly (e.g. `three_column` needs exactly 3 of each)
- Each body item is either a single string or a list of bullet strings
- Bold a key metric/date inside any bullet or label by wrapping it in `**...**` (e.g. `Saves **~$4.5M/year**`) — renders bold while inheriting the template's font and color. Use sparingly; see **House Style**.
- Omit `footnote` entirely on slides with no source to cite
- No trailing periods on titles or labels; write column/row labels in **Title Case** (v2 house style), optionally led by an icon cue — see **House Style**

### Step 5 — Generate the .pptx File

Run the build script — no installation needed, it uses only the Python standard library. It's the canonical shared copy at `~/.claude/skills/_shared/scripts/build_template_deck.py` (also used by `summary-builder`) — do not use a per-skill copy:

```bash
python3 "$HOME/.claude/skills/_shared/scripts/build_template_deck.py" \
  "$HOME/Documents/Deck Style Template.pptx" \
  "$TMPDIR/deck_spec.json" \
  "$TMPDIR/deck_output.pptx"
```

If it fails, read the traceback, fix the spec JSON (most failures are a role name typo or an array length mismatch), and re-run. Do not give up after one error.

### Step 6 — Save to Google Drive

#### Detect the Mount

```bash
GDRIVE_ROOT=""
for dir in "$HOME/Library/CloudStorage"/GoogleDrive-*@capitalone.com/; do
  [ -d "$dir" ] && GDRIVE_ROOT="$dir" && break
done
if [ -z "$GDRIVE_ROOT" ]; then
  for dir in "$HOME/Google Drive File Stream" "/Volumes/GoogleDrive"; do
    [ -d "$dir" ] && GDRIVE_ROOT="$dir" && break
  done
fi
echo "Drive root: $GDRIVE_ROOT"
```

#### Confirm Save Location

Present options: My Drive (default), My Drive subfolder, Shared drive, or local `./output/`.

Always say:
> "I'll save this to `[full path]`. Does that work, or would you like a different folder?"

Wait for confirmation, then copy:
```bash
cp "$TMPDIR/deck_output.pptx" "/confirmed/drive/path/<Initiative> - <YYYY-MM-DD>.pptx"
```
Filename matches `pdlc-orchestrator/references/step-map.md` Step 4's naming exactly.

#### Retrieve the Google Drive URL

```bash
FILE_PATH="/confirmed/drive/path/[Deck Title] - [YYYY-MM-DD].pptx"
for i in 1 2 3; do
  FILE_ID=$(xattr -p "com.google.drivefs.item-id#S" "$FILE_PATH" 2>/dev/null)
  [ -n "$FILE_ID" ] && break
  sleep 5
done

if [ -n "$FILE_ID" ]; then
  echo "Drive URL: https://drive.google.com/file/d/$FILE_ID/view"
  echo "Slides URL: https://docs.google.com/presentation/d/$FILE_ID/edit"
else
  echo "File saved. Find it at: $FILE_PATH"
fi
```

Report to the user:
- File path
- Google Drive preview URL
- Google Slides editor URL (note: opens as uploaded .pptx — use **File → Save as Google Slides** to fully convert)
- Number of slides generated
- Any slides flagged as needing real data or designer polish

---

## Edge Cases

| Situation | Response |
|-----------|----------|
| No outline yet | Invoke `strategy-deck-builder` first, then return here |
| Content doesn't fit any of the 11 layouts | Pick the closest fit and note the compromise to the user — never invent a new layout or custom styling |
| Column/row count mismatch (e.g. 5 items for `three_column`) | Ask the user whether to trim to fit or switch to a layout with more slots |
| Google Drive not mounted | Save to `./output/` and note manual upload needed |
| build script fails | Read the traceback — check for a bad `layout` key or wrong-length `col_labels`/`col_bodies` array before anything else |

---

## Quality Check (Silent, Before Saving)

**Story & Structure**
- [ ] Slide titles tell a coherent story when read in sequence
- [ ] Each slide communicates exactly one point
- [ ] No two consecutive slides use the same layout key
- [ ] Cover slide has deck title + subtitle

**Content Quality**
- [ ] Sources/dates cited via `footnote` on all data slides
- [ ] No filler phrases ("in order to", "because of the fact that") in bullets
- [ ] No periods on bullets or titles
- [ ] Every `col_bodies`/`row_bodies` array matches its layout's required count

**Styling Fidelity**
- [ ] Every slide's `layout` key is one of the 11 approved keys — nothing invented
- [ ] Spec JSON never introduces a color, font, or position — the template's own layouts supply all of that
- [ ] Column/row labels are in Title Case (v2 house style), not ALL CAPS
- [ ] Inline emphasis uses only `**...**` bold on key metrics/dates — no hardcoded colors, fonts, or sizes
- [ ] Python script runs without errors before the file is uploaded

If any CRITICAL item fails (missing thesis, broken narrative sequence, script error, invented styling), fix it before saving — don't hand off a deck that fails its own checklist.

---

## Editing This Skill

Edit this SKILL.md file directly in this skill's installed directory. It is the canonical version.
