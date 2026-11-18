---
name: summary-builder
description: Review a PowerPoint, Word, or PDF document and produce a 3-slide executive "preview" PowerPoint using Capital One's Deck Style Template — a title slide, then What/Why/How/Success, then Risks/Open Questions/Next Steps. Use when the user asks to "summarize", "review", "create a preview/summary of", "build a one-pager from", or "extract the key points of" a deck, doc, or PDF — especially product, strategy, or initiative artifacts.
user-invocable: true
disable-model-invocation: false
allowed-tools: Read, Write, Bash(python3 *)
metadata:
  author: fpm210
  version: "2.0.0"
---

# Summary Builder

You are reviewing a source document (PowerPoint, Word, or PDF) on behalf of a **product manager** and producing a polished "preview" PowerPoint styled with Capital One's Deck Style Template. The user reads code but does not write it — explain anything technical in plain English.

A **preview** answers a leadership expectation: it should state what the team is trying to do, why, how, how they'll know it's working, and what risks/open questions remain — while explicitly inviting feedback, not presenting a finished decision. Every content slide leads with a specific, declarative title (not a generic topic label) — e.g., "We propose launching MDP Phase 1 with a limited-scope pilot."

## What the skill produces

A 3-slide PowerPoint. **Standalone use:** saved in a `Summaries/` subfolder inside the source file's directory, as `Summaries/{source-stem} - Preview.pptx`. **When run as part of the `/pdlc-orchestrator` pipeline (Step 2):** name it `<Initiative> - Preview.pptx` per `pdlc-orchestrator/references/step-map.md`, saved directly in the initiative's working folder (no `Summaries/` subfolder, since the whole folder already scopes to that initiative).

- **Slide 1 — Title.** Source title as the deck title, with "PREVIEW  |  {date}  |  Source: {filename}" as the subtitle. Uses the template's `cover` layout.
- **Slide 2 — Objective.** A headline title stating the core recommendation or ask, followed by four labeled columns using the template's `four_column` layout (labels in Title Case, each optionally led by an icon cue — see **House Style**):
  - What We're Trying To Do
  - Why Now
  - How We'll Do It
  - How We'll Know It's Working
- **Slide 3 — Risks & Open Items.** A headline title naming the key risk or decision needed, followed by three labeled columns using the template's `three_column` layout:
  - Risks & Mitigations — each risk paired with a mitigation and responsible stakeholder
  - Open Questions — unresolved strategic or tactical questions
  - Next Steps / Needed From You — two sub-sections (Next Steps, Needed From You) in one column

## Shared conventions

Apply the word-diet and em-dash-ban rules from
`~/.claude/skills/_shared/references/style-conventions.md`; the House Style section
below (Title Case, `**...**` bold-one-metric rule, icon cues, palette) is that same
shared convention, kept here only because it's mapped to this skill's specific
column/layout shapes. **This skill is excluded from the shared TL;DR-first-page/slide
convention** — its entire output already is a condensed preview (title, objective,
risks), so a TL;DR in front of a TL;DR would be redundant.

## Styling — Deck Style Template only

**Non-negotiable rule:** every slide is built by grafting onto the template bundled with this skill at `<skill-dir>/assets/Deck Style Template.pptx` using its own `cover`, `four_column`, and `three_column` layouts. Placeholder shapes are left with an empty `<p:spPr/>` so PowerPoint inherits position, fill, font, and bullet style entirely from the template's layout/master/theme. Never hardcode a color, font, or position — the template supplies all of that.

The template's `four_column`/`three_column` layouts are side-by-side, not the previous 2×2 grid — this is a deliberate compromise to stay inside the template's approved layout set. Column order for slide 2 is What → Why → How → Success, read left to right.

## House Style — v2 "Card" Look (layered on the Deck Style Template)

The Deck Style Template still supplies every background, font, and theme color — never hardcode any of those. These are **content and formatting conventions applied on top**, so previews match the approved v2 card style:

- **Labels in Title Case**, not ALL CAPS — "What We're Trying To Do", not "WHAT WE'RE TRYING TO DO".
- **Bold the one or two key numbers, dates, or deltas in each bullet** by wrapping them in `**...**` — e.g. `Acxiom cost drops to **~$900K/year**` or `Contract expires **May 30, 2027**`. The build script renders just that span bold while the template's font and color still apply. Bold sparingly — metrics and dates, never whole bullets.
- **Phased or grouped columns** use the sub-labeled body pattern (`[["Phase 1 — Infrastructure", ["bullet", …]], ["Phase 2 — Journey", […]]]`) so each sub-header renders bold above its own bullets. Ideal for a "How We'll Do It" column that breaks into Phase 1/2/3.
- **Eyebrow / kicker (optional):** a short section label the deck can carry above the title (e.g. "Platform Strategy & Business Case"). Fold it into the title line if it adds context.
- **Icon cue on each label (optional polish):** the v2 look leads each column label with a small icon. True Material Icons need the card-style source deck and are a designer step; in a template-graft build, either omit them or prefix a plain-text symbol that renders in the template font. Suggested mapping — What/goal `⚑` · Why-now/timing `⏱` · How/build `⚙` · Metrics/success `▲` · Risks `⚠` · Open questions `?` · Next steps `✓`.
- **Emphasize the success/outcomes column** as the visual anchor (v2 tints it light-blue). A single placeholder can't be tinted without hardcoding color, so signal emphasis instead by making that column's metrics the most concrete and bolding them.

**Reference palette & fonts** — documented so the intended look is on record and for briefing a designer; normal builds inherit these from the template, so don't hardcode them: Capital One blue `#0066CC` accents; slate `#0F172A` titles/labels and `#475569` body text; light card border `#E2E8F0`; success-card tint `#EDF5FF` with border `#D0E5FF`. Fonts: Optimist (display/body), Inter, Material Icons (glyphs).

## Skill Base Path

Determine the directory where this skill is installed (the directory containing this SKILL.md file). All script paths below are relative to that directory, **except `build_template_deck.py`**, which is the shared canonical copy at `~/.claude/skills/_shared/scripts/build_template_deck.py` (also used by `presentation-builder`) — never a per-skill copy.

Example: If installed at `.claude/skills/summary-builder/`, then `scripts/extract_text.py` resolves to `.claude/skills/summary-builder/scripts/extract_text.py`.

## How to run the skill

### Step 1 — Get the source file path

If the user already named a file, use it. Otherwise ask: *"Which document should I summarize? Send me the file path."* Accept `.pptx`, `.docx`, or `.pdf`.

Validate the file exists before continuing. If it doesn't, ask the user to re-share the path.

### Step 2 — Extract the text

Run the appropriate extractor:

- **`.pptx` or `.docx`** — run `python3 <skill-dir>/scripts/extract_text.py "<path>"` (where `<skill-dir>` is the directory containing this SKILL.md) — prints plain text to stdout. Capture it for synthesis.
- **`.pdf`** — use the **Read** tool directly. For PDFs longer than 10 pages, read in chunks using the `pages` parameter (e.g., `pages: "1-10"`, then `pages: "11-20"`).

### Step 3 — Synthesize draft answers

Read the extracted text and draft answers to each question. These are **drafts** — you will review them with the user in Step 4 before anything is generated. Guidelines:

- **Slide titles.** For slide 2, write one declarative title stating the core recommendation or ask (what + why, combined) — a specific claim, not a topic label. For slide 3, write one declarative title naming the single biggest risk or decision needed. Draw the framing directly from the source; don't invent a stronger claim than the source supports. No period at the end.
- **3-6 bullets per column.** Each bullet ≤ 20 words. Lead with the noun/verb, not "the document says".
- **Apply the word diet to every bullet:** cut "in order to" → "to", "because of the fact that" → "because", start with an action verb, use parallel construction across bullets in the same column, no trailing periods.
- **Avoid em dashes (—) in all generated titles and bullets.** The user's writing style disfavors them, so do not use them as a default separator. Restructure instead: use a comma, a colon, parentheses, or split into two shorter sentences. A rare em dash is acceptable, but em dashes should not appear frequently across the deck.
- **Bold the single key figure in a bullet** by wrapping it in `**...**` — the metric, date, or delta that matters most (e.g. `**~$900K/year**`, `**May 30, 2027**`, `**0% to 70%+**`). One or two per bullet at most; see **House Style**.
- **Quote the source's framing when possible** — don't editorialize or add information not in the source.
- **For each of the four columns (What/Why/How/Success), decide: did the source actually answer this?** If yes, write the bullets. If the source is silent on a column, use a single bullet noting that and move on — this format has no separate gaps page.
- **Risks**: extract any explicit risks, dependencies, blockers, or open questions from the source. For each, propose a *Mitigation Option* (your best inference, or "TBD — needs stakeholder input") and a *Responsible Stakeholder* (a role like "Product", "Eng Lead", "Legal", "Risk", "GTM" — never a personal name unless one is in the source). If the source has zero risks, infer 2-4 likely risks for an initiative of this type and clearly mark them as inferred.
- **Next Steps**: identify 2-4 concrete actions required to advance the initiative. Each step should lead with an action verb (e.g., "Align with Legal on…", "Complete scoping for…") and name the responsible role. Draw from the source where possible; clearly mark any inferred steps.
- **Open Questions**: list 2-4 unresolved strategic or tactical questions that are still unanswered.
- **Needed Responses**: list 1-3 specific asks, decisions, or approvals that are blocking progress. For each, name the stakeholder role responsible for providing the response and the reason it's needed.

### Step 4 — Review each question with the user

Do **not** silently generate the deck. Walk the user through the drafted answers question by question and update them based on their feedback. This is the core review loop — each of the seven questions must be reviewed and its answer confirmed or revised before you write the JSON.

Present the drafts grouped by slide, in this order, showing the drafted bullets under each question label:

**Slide 2 — Objective**
1. What We're Trying To Do
2. Why Now
3. How We'll Do It
4. How We'll Know It's Working

**Slide 3 — Risks & Open Items**
5. Risks & Mitigations (each with mitigation + stakeholder)
6. Open Questions
7. Next Steps / Needed From You

For each question, do a **silent quality pass first**, then show the result and ask for confirmation:

- [ ] The answer is grounded in the source — nothing fabricated. Anything inferred or absent is clearly marked "TBD" or "inferred".
- [ ] 3–6 bullets, each ≤ 20 words, parallel construction, no trailing periods, no filler ("in order to", "the document states that").
- [ ] For risks: every risk has a mitigation and a stakeholder role (or explicit "TBD") folded into its bullet.
- [ ] The two slide titles are complete, specific, declarative sentences with no trailing period.

Then present them efficiently — show all seven drafted answers plus the two slide titles at once (a numbered list is fine, so the user can react to several at a time) and ask: *"Here are the drafted answers for each section. Tell me what to change — or say 'looks good' and I'll build the deck."* Apply every requested edit, re-run the quality pass on the changed answers, and echo back the updated version. Repeat until the user approves. Only then continue to Step 5.

Keep it PM-friendly: show the drafted bullets in plain text, not JSON. Don't ask the user to edit JSON.

### Step 5 — Write the JSON spec

Once the user has approved the reviewed answers, write a JSON file at `$TMPDIR/deck_spec.json` in the shape the template-grafting build script expects — three slides, each naming one of the template's approved layout keys (`cover`, `four_column`, `three_column`):

```json
{
  "slides": [
    {
      "layout": "cover",
      "content": {
        "title": "<Source stem> — Preview",
        "subtitle": "PREVIEW  |  <today's date YYYY-MM-DD>  |  Source: <source filename>"
      }
    },
    {
      "layout": "four_column",
      "content": {
        "title": "<one-sentence recommendation/ask>",
        "col_labels": ["What We're Trying To Do", "Why Now", "How We'll Do It", "How We'll Know It's Working"],
        "col_bodies": [
          ["what bullet 1", "what bullet 2", "..."],
          ["why bullet 1", "..."],
          ["how bullet 1", "..."],
          ["Self-service rises **0% to 70%+**", "Cost drops to **~$900K/year**", "..."]
        ]
      }
    },
    {
      "layout": "three_column",
      "content": {
        "title": "<one-sentence risk/decision statement>",
        "col_labels": ["Risks & Mitigations", "Open Questions", "Next Steps / Needed From You"],
        "col_bodies": [
          ["Risk 1 — Mitigation: ... [Stakeholder]", "Risk 2 — Mitigation: ... [Stakeholder]", "..."],
          ["Open question 1", "Open question 2", "..."],
          [["NEXT STEPS", ["action 1 [owner]", "action 2 [owner]"]], ["NEEDED FROM YOU", ["ask 1 [from: role] — reason", "..."]]]
        ]
      }
    }
  ]
}
```

Notes on the shape:
- Each column's body is normally a flat list of bullet strings.
- The third column of slide 3 is the one exception: it's a list of `[label, [bullets]]` pairs (Next Steps, then Needed From You) rendered as two labeled sub-sections inside one column — this is how the build script's `sub_labeled_body` renders two sub-groups in a single placeholder.
- Fold each risk's mitigation and stakeholder into its bullet string (`"Risk — Mitigation: ... [Stakeholder]"`), and each next step's owner into its bullet string (`"Action [Owner]"`) — the layout only has one body slot per column, not separate fields per risk.
- Every column and label is always included — use inferred values clearly marked as such (e.g., "TBD — needs stakeholder input") if the source doesn't address something directly.

### Step 6 — Generate the PowerPoint

Determine the skill's base directory (the folder containing this SKILL.md), and the output path: standalone use → `<source_dir>/Summaries/<source_stem> - Preview.pptx` (a `Summaries/` subfolder inside the source file's directory, created automatically); pipeline use (Step 2) → `<initiative-folder>/<Initiative> - Preview.pptx` directly. The build script is the canonical shared copy at `~/.claude/skills/_shared/scripts/build_template_deck.py` (also used by `presentation-builder`) — do not use a per-skill copy. Run:

```bash
SKILL_DIR="$(dirname "$(realpath "${BASH_SOURCE[0]:-$0}")")"
python3 "$HOME/.claude/skills/_shared/scripts/build_template_deck.py" \
  "$SKILL_DIR/assets/Deck Style Template.pptx" \
  "$TMPDIR/deck_spec.json" \
  "<output_path>"
```

Quote all paths because filenames often contain spaces. If it fails, read the traceback — most failures are a bad `layout` key or a `col_bodies`/`col_labels` array whose length doesn't match the layout's column count (3 for `three_column`, 4 for `four_column`).

### Step 7 — Save to Google Drive

After generating the `.pptx`, apply the Google Drive saving logic from the `google-drive` skill (`.claude/skills/google-drive/SKILL.md`):

1. **Detect the Drive mount** using the macOS detection logic in that skill.
2. **Ask the user where to save** — present My Drive (default), a My Drive subfolder, or a Shared drive. Suggest `My Drive/Summaries/` as a sensible default.
3. **Confirm before writing** — state the full path and ask for explicit approval before copying the file there.
4. **Copy the generated file** to the confirmed Drive path.
5. **Retrieve the Google Drive URL** using the `xattr` method (wait up to 10 seconds for sync). Return both the Drive preview link and the Google Slides editor link.
6. If Drive is not mounted, leave the file at the local `Summaries/` path and suggest manual upload.

### Step 8 — Confirm and offer follow-ups

Tell the user where the file landed (full local path and Google Drive URL if applicable). Offer to revise specific slides or bullets if they want.

## Conventions

- **Always preserve the source's own terminology.** If the source calls it "the platform" or "Marketing Data Platform (MDP)", use that exact phrasing — don't translate to generic terms.
- **Avoid speculation.** Do not invent metrics, timelines, owners, or budgets that aren't in the source. Mark them "TBD" instead.
- **PM-friendly tone.** Plain English. No internal jargon unless it's already in the source.
- **Never fabricate stakeholders.** If a risk has no clear owner, say "TBD" for the stakeholder.
- **Never modify the source file.** Read-only.

## Edge cases

- **Source is a slide deck with mostly visuals/diagrams** — the extractor only pulls text. Tell the user up front: "Heads up: this deck is image-heavy, so I'm working from the visible text and slide titles only. Some context may be missing." Then proceed.
- **Source is very short (< 1 page of content)** — still produce all 3 slides. Use fewer bullets per column (1-2). The risks slide may end up sparse — that's fine.
- **Source is very long (> 50 pages of extracted text)** — focus the summary on the *executive* level. Don't try to capture every detail. Lean on titles, section headers, and explicit "objectives"/"goals"/"risks" callouts.
- **Output file already exists** — overwrite it. Don't ask. The user can always re-run.
