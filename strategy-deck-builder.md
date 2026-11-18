---
name: strategy-deck-builder
description: "Transform unstructured text into a Blue Box Deck outline with narrative talking points and data suggestions, exported as a Word doc to Google Drive. Use when the user says 'build a deck', 'create a strategy deck', 'turn this into a BBD', 'make a Blue Box outline', 'build a presentation outline', 'deck outline', 'strategy presentation', or 'turn my notes into a deck'."
user-invocable: true
disable-model-invocation: false
allowed-tools: Read, Write, Bash(python3 *)
metadata:
  author: fpm210
  version: "1.0.0"
  category: strategy
---

# Strategy Deck Builder

## Overview

This skill transforms unstructured text (notes, emails, briefs, research docs, brain dumps) into a structured **Blue Box Deck (BBD) outline** following Capital One's BBD methodology. It produces:

1. A **slide-by-slide outline** with thesis headlines, supporting bullets, and narrative talking points
2. **Data gap flags:** specific data points to research or collect to strengthen each argument
3. A **Word document** exported directly to Google Drive

---

## Blue Box Deck Methodology (Reference)

The BBD framework has three core components:

### 1. Answer to the Case (ATTC)
- Every deck must answer a clear question: *What is the problem, and what do you recommend?*
- The ATTC is your **hypothesis**: state it at the top, then prove it slide by slide
- If you read only the slide titles, the ATTC should be fully clear
- Start with the recommendation, not the process

### 2. Pyramid Logic
- Structure: **Overarching ATTC → supporting arguments → evidence/data**
- Each slide supports one pillar of the argument
- Pillars collectively prove the ATTC
- Think top-down: conclusion first, then "why" in descending order of importance

### 3. Slide Structure (Two Components Only)
- **Thesis:** A complete sentence headline. The single idea the slide proves. The lede, never buried.
- **Support:** Bullets, data, visuals that back the thesis. Never contradict it.

### BBD Rules of the Road
- One idea per slide
- Thesis is always a complete declarative sentence
- Reading headlines alone should tell the whole story
- Content should be what you *discovered*, not what you *did*
- Avoid process-report framing ("We did X, then Y"); use insight framing ("X reveals Y")
- Visually: bold sparingly, only to signal the one detail per page that matters most

---

## Shared conventions

Apply the em-dash ban, standalone-output rule, word diet, and v2 "Card" house style
(Title Case labels, `**...**` bold-one-metric rule, icon cues, palette) from
`~/.claude/skills/_shared/references/style-conventions.md` to everything this skill
generates: the ATTC, deck header, theses, support bullets, talking points, data gap
flags, and the exported Word document. This outline feeds the `presentation-builder`
skill, which builds the `.pptx` on the Deck Style Template — never specify styling here
(colors, fonts, backgrounds), only shape the content per those shared conventions.

---

## Procedure

### Step 0: Read upstream strategy work first, if it exists

Before asking Step 1's intake questions, check whether the PM already has a
`working.md` from `/product-strategy-builder` (either they name a path, or the
orchestrator passes one in). **If one exists, read it first:**
- **Audience & decision sought** — draw from Q5 (success metrics) and the risk-tier
  info already captured there. Confirm with the PM rather than re-asking cold: *"Based
  on your strategy work, it sounds like the audience is [X] and the decision sought is
  [Y] — does that still hold?"*
- **ATTC candidate** — Q9 ("proposed approach") is the starting hypothesis; don't
  re-derive it from scratch.
- **Pillars** — if the strategy names multiple supporting pillars, map them directly to
  BBD pillar slides rather than re-discovering them from raw notes.
- **Data gaps** — carry the "Open Questions / Follow-ups" list over as data-gap flags.

Only ask Step 1's questions for whatever `working.md` doesn't already answer. If no
`working.md` exists (a PM using this skill standalone), proceed with Step 1 as normal.

### Step 1: Intake & Clarification

When invoked, ask the user:

> "I'll transform your content into a Blue Box Deck outline using Capital One's BBD methodology. Please paste or describe the source material: notes, a doc, an email thread, a strategy brief, whatever you have. The messier the better."

If the user provides a file path, read it. If they paste text, work from that.

Then ask, one at a time, waiting for a response before the next (skip any the user has already answered, or already covered by an upstream `working.md` per Step 0):

1. **Audience:** Who is the primary audience, and what is their role relative to this work?
2. **Objective:** What are we trying to accomplish: a decision, awareness, partnership, buy-in?
3. **Decision sought:** What specific action or approval should they take after reading it?

If the user says they're not sure, proceed anyway. Flag the ATTC as a draft hypothesis they should validate.

### Step 1b: Select a Narrative Arc

Before drafting the ATTC, pick the overall story arc based on the objective from Step 1. This decides section order; the Pyramid Logic in Step 3 still governs structure within each section.

| Objective | Arc |
|---|---|
| Solving a problem, fixing what's broken | **Situation → Complication → Resolution** |
| Pursuing a growth opportunity, launching something new | **Opportunity → Analysis → Recommendation → Execution** |
| Customer/product strategy, experience redesign | **Customer → Product → Strategy → Roadmap** |
| Process change, governance update, operating model | **Context → Framework → Application → Next Steps** |

If the objective is ambiguous between two arcs, ask: "This could follow [Arc X] or [Arc Y]; which feels closer to your story?"

### Step 1c: Confirm the Inputs Before Building

Building the outline is expensive work; don't do it on a misread. Play back everything you captured and let the user correct it first:

> "Before I build the outline, here's what I've got:
> - **Audience:** [answer]
> - **Objective:** [answer]
> - **Decision sought:** [answer]
> - **Narrative arc:** [selected arc]
>
> Does this look right, or should I adjust anything before I build?"

Wait for the user to confirm or correct. If they correct anything, update the captured answers and replay the summary again. Only proceed to Step 2 once the user confirms.

### Step 2: Analyze the Source Material

Silently analyze the input and identify:

- **The core problem or opportunity** being addressed
- **The recommended action or conclusion** (explicit or implied)
- **Key supporting arguments** (3–5 distinct "why" pillars)
- **Data and evidence present** in the source material
- **Gaps:** arguments asserted without data, claims that need validation

Use this analysis to draft the ATTC.

### Step 3: Build the BBD Outline

Produce the outline using this structure:

#### Deck Header
```
DECK TITLE: [Action-oriented title]
ANSWER TO THE CASE (ATTC): [One complete sentence, the recommendation]
AUDIENCE: [Who this is for]
DECISION SOUGHT: [What action or approval this deck is driving toward]
```

#### Standard Slide Sequence

Use this sequence as the default, adapting to content:

1. **Cover / Agenda:** Title + presenter + date + optional agenda
2. **Context / Situation:** What is happening in the environment that makes this relevant now?
3. **Problem Statement:** What specific problem are we solving? Why does it matter?
4. **ATTC / Recommendation:** State the answer to the case clearly and boldly
5. **Pillar Slides (3–5):** One slide per "why" argument supporting the ATTC
6. **Data / Evidence:** Quantitative proof for each pillar (can be embedded in pillar slides or separate)
7. **Risks / Mitigations:** Acknowledge tradeoffs; show you've thought it through
8. **Next Steps / Ask:** Specific, dated, owner-assigned actions
9. **Appendix** (optional): Supporting detail, methodology, raw data

#### Per-Slide Format

For each slide, output:

```
SLIDE [N]: [SLIDE TYPE]
─────────────────────────────
THESIS: [Complete declarative sentence, this is the slide headline]

SUPPORT BULLETS:
• [Primary point]
  – [Secondary detail]
  – [Secondary detail]
• [Primary point]
  – [Secondary detail]
• [Primary point]

TALKING POINTS (narrative for the presenter):
[2–4 sentences the presenter would say aloud to bring the slide to life. Written in plain English, not bullet style.]

DATA GAPS & RESEARCH FLAGS:
⚑ [Specific data point needed to strengthen this argument]
⚑ [Specific metric, study, or source that would make this claim bulletproof]
```

#### Title Writing Rules

Every THESIS line must:
- Be a **complete sentence**, not a label ("Branch profitability improved by $3M, beating goal by 50%," not "Branch Performance")
- Convey the **"so what,"** not just the topic
- Have **no period** at the end
- Read coherently alongside every other thesis in sequence; that sequence is the whole story

#### Word Diet

Apply before finalizing bullets and talking points:
- "in order to" → "to"
- "because of the fact that" → "because"
- Start bullets with action verbs
- Use parallel construction within a list
- No periods at the end of bullets

### Step 4: Self-QA Against BBD Rules

Before finalizing, silently check each slide against:
- [ ] Thesis is a complete sentence (not a fragment or topic label)
- [ ] Thesis contains the key insight, not just the topic
- [ ] Support bullets back the thesis; none contradict it
- [ ] Only one idea per slide
- [ ] Reading all theses in sequence tells the ATTC story
- [ ] Word diet applied: no filler phrases, bullets start with action verbs
- [ ] No em dashes anywhere in the output; semicolons/colons used sparingly, not as a substitute
- [ ] No periods on theses or bullets
- [ ] No revision-referencing language ("this revision," "previously," "no longer," "used to be," "what changed") anywhere in theses, bullets, talking points, or footnotes, unless the user explicitly asked for a changelog/diff deliverable

If any slide fails, fix it before outputting.

#### Pre-Output Critique (for decks going to VP+ audiences or with a Strategy ask)

Before presenting the outline, briefly review it from three perspectives and note any findings:
- **Story:** Do the theses alone, read in order, tell a coherent narrative that proves the ATTC?
- **Clarity:** Is any bullet wordy, passive, or non-parallel with its siblings?
- **Audience:** Is the detail level right for who's reading this: too in-the-weeds, or too high-level to be actionable?

Fix anything CRITICAL or HIGH before showing the outline to the user; note MEDIUM/LOW items inline if you keep them.

### Step 5: Output the Outline

Present the full outline in the conversation so the user can review it inline.

Then say:

> "Here's your Blue Box Deck outline. Review the theses: if you read them in order, they should tell your whole story without the supporting bullets. When you're ready, I'll export this as a Word document to your Google Drive."

### Step 6: Export to Google Drive

When the user approves (or says "export it", "looks good", "send to Drive", etc.), invoke the **google-drive skill** to generate a Word document.

#### Document Structure for Export

Generate a `.docx` file with this structure:

**Title Page section:**
- Deck Title (Heading 1)
- ATTC statement (styled as a call-out or bold paragraph)
- Audience + Decision Sought (normal text)

**For each slide:**
- Slide number + type as Heading 2 (e.g., "Slide 3: Problem Statement")
- Thesis as bold paragraph (the headline)
- Support bullets as bulleted list
- "Talking Points" as a labeled italic block
- "Data Gaps" as a labeled block with ⚑ flags

**Title Page section:** add a TL;DR page immediately after the title page, per
`_shared/references/style-conventions.md` (Summary / Key Points / Why It Matters),
then a `<!--pagebreak-->` marker before the first slide section begins.

**Footer on each page:** "Blue Box Deck Outline: [Deck Title], Draft [Date]"

Filename: `<Initiative> - BBD Outline - <YYYY-MM-DD>.docx` — matches
`pdlc-orchestrator/references/step-map.md` Step 3's naming exactly; "Deck Title" and
"Initiative" are the same string when running as part of the guided pipeline.

Save to the user's Google Drive (detected via the google-drive skill's mount detection).

---

## Handling Edge Cases

### "I don't have a recommendation yet"
Proceed anyway. Draft a hypothesis-as-ATTC and label it clearly:
> `ATTC (DRAFT HYPOTHESIS, validate with stakeholders): [statement]`

### Very long or complex source material
Summarize first, then build. Tell the user:
> "This is a dense document. I'm identifying the 3–5 strongest arguments before building the outline."

### Source material is already a deck or structured doc
Extract the underlying argument structure and reframe it in BBD format. Strip process-report language ("we did X") and replace with insight language ("X reveals Y").

### Multiple possible ATTCs
Surface them explicitly:
> "I see two possible answers to the case in your material. Which direction do you want to argue?"
Then list the options and let the user choose before building.

---

## Quality Signals

A good BBD outline passes this test: **read only the THESIS line on each slide, in order. Does the story make sense? Does it answer the case?** If yes, the outline is solid. If not, the theses need revision.

Remind the user of this test when you deliver the outline.
