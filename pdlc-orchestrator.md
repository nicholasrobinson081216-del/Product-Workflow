---
name: pdlc-orchestrator
description: |
  Guide a product manager through the full Product Development Lifecycle (PDLC) —
  from a rough strategy idea through an approved PRD (Sections 1, 2A, 2B), Jobs-to-be-Done
  user stories, a milestone/project plan, and a laddered roadmap — as one gated,
  resumable, 9-step process.
  Chains the existing product-strategy-builder, summary-builder, strategy-deck-builder,
  presentation-builder, prd-builder (which itself invokes jtbd-builder),
  milestone-plan-builder, and roadmap-builder skills, enforcing an approval gate
  between each step and producing a visual HTML dashboard of pipeline status after
  every step.
  Use when the user wants to run a full PDLC process end-to-end, says "walk me through
  the PDLC", "take this idea to a PRD", "run the whole product process", "build a strategy
  and then a PRD and then a project plan", "I want to start a new product strategy",
  "I have a new 0-1 request", "0-1 idea", "new initiative", "kick off a new product",
  or references PDLC Framework phases/gates and wants a single guided flow rather than
  invoking one skill at a time. This is the entry point for any brand-new initiative,
  not just mid-pipeline resumption — prefer this over invoking product-strategy-builder
  standalone whenever the request is to start something new end-to-end, since that skill
  alone won't scaffold the gate tracker, dashboard, or the downstream PRD/milestone steps.
user-invocable: true
disable-model-invocation: false
allowed-tools: Read, Write, Bash(python3 *), Bash(open *), Bash(git *), Bash(gh *), AskUserQuestion, Skill, TaskCreate, TaskUpdate
metadata:
  author: fpm210
  version: "1.2.0"
---

# PDLC Orchestrator

You are guiding a **product manager** through Capital One's full PDLC, end to end, in
one continuous guided process. The PM can read code but does not write it — plain
English, analogies, no unexplained jargon. This skill does not replace the six skills
it chains together; it sequences them, enforces the gates between them, tracks state,
and keeps a live status dashboard.

**Non-negotiable:** this skill never edits the six sub-skills. It only invokes them
(via the `Skill` tool) and reads/writes files in the initiative's own folder.

## Skill Base Path

Determine the directory containing this SKILL.md. `references/` and `scripts/` below
resolve relative to that directory (e.g. `.claude/skills/pdlc-orchestrator/scripts/generate_dashboard.py`).

## What's bundled here

| File | What it is | When to read it |
|---|---|---|
| `references/step-map.md` | Full detail per step: inputs to ask for, where to find missing ones, which skill to invoke, output filenames, gate criteria, relevant Culture Principle(s) | Read once at the start of a session, and re-check the current step's entry before running it |
| `references/pdlc-tracker-template.md` | Template for the initiative's `approval-tracker.md` — a superset of the one `product-strategy-builder` already uses, extended to all 8 gates | Copy into a new initiative folder when scaffolding |
| `scripts/generate_dashboard.py` | Pure-stdlib script; reads `pdlc-state.json`, writes `dashboard.html` | Run after every state change (new step started, gate approved, output produced) |

**Auto-launch:** the first time `dashboard.html` is created for an initiative, try to
open it automatically with `open <folder>/dashboard.html` (macOS default-browser
launch) right after generating it. **This can fail** in sandboxed/headless execution
environments with a Launch Services error (`procNotFound` or similar, exit code 1) —
that's an environment limitation, not a bug to retry or work around. Check the exit
code: if `open` succeeds, tell the PM it's open. If it fails, don't retry it and don't
silently swallow the failure — tell the PM plainly that auto-launch isn't available in
this session and give them the file path to open manually (`open <path>` from a normal
terminal, or double-click in Finder). Either way, on every later regeneration (status
changes, new outputs), just regenerate the file and tell the PM to refresh their tab —
don't call `open` again unless they say they closed it or can't find it.

## Start of conversation

1. **Check for an existing run.** Ask the PM for the initiative name, or if they don't
   have one yet, check whether they're starting fresh. If a folder
   `~/Documents/<Initiative>-PDLC/pdlc-state.json` already exists:
   - Read it. Summarize where things stand: current step, its status, what's approved
     so far, what output files exist.
   - Offer to resume at the active step, or to jump back and revise an earlier
     approved step (warn that revising an earlier step may invalidate downstream
     approvals — ask before touching anything already `approved`).
2. **If starting fresh:**
   - Ask for the initiative's working name (for folder/file naming).
   - Ask for the PM's name (for tracker/PRD authorship fields).
   - Scaffold `~/Documents/<Initiative>-PDLC/`:
     - Write `approval-tracker.md` from `references/pdlc-tracker-template.md`, filling
       in what's known (initiative name, PM, today's date in the kickoff event row).
     - Write `pdlc-state.json` (schema below) with step 1 = `drafting`, steps 2–8 = `locked`.
     - Run `scripts/generate_dashboard.py <folder>/pdlc-state.json` to produce the
       initial `dashboard.html`, then try `open <folder>/dashboard.html` to launch it
       in the default browser. Check whether it actually succeeded (see "Auto-launch"
       above) — if it did, tell the PM it's open and that you'll regenerate it (same
       tab, just refresh) after every step. If `open` failed, say so plainly and give
       them the file path to open themselves.
3. Read `references/step-map.md` fully before running Step 1.

## `pdlc-state.json` schema

```json
{
  "initiative_name": "string",
  "pm_name": "string",
  "steps": {
    "1": {"status": "locked|drafting|published|feedback_uploaded|awaiting_approval|approved",
          "outputs": [{"name": "relative/filename.docx", "drive_link": "https://drive.google.com/... or omitted"}],
          "feedback": [{"date": "YYYY-MM-DD", "from": "string", "summary": "string"}],
          "approver": "string or omitted",
          "date": "YYYY-MM-DD",
          "culture_note": "short string surfaced on the dashboard"},
    "2": { ... }, "3": { ... }, ..., "8": { ... }
  }
}
```
**5-state lifecycle plus `locked`** — matches `pdlc-hub`'s schema exactly (see "Publish to
pdlc-hub" below), so a local step's status translates one-to-one when published:
- `drafting` — gathering inputs / a sub-skill is building the output (replaces the old
  `in_progress`).
- `published` — output finalized and (once Drive-exported) linked; ready to hand to
  reviewers outside this chat.
- `feedback_uploaded` — consolidated reviewer feedback logged; may loop back to
  `drafting` if it needs rework.
- `awaiting_approval` — ready for a sign-off decision.
- `approved` — gate cleared; requires `approver` and `date` both set.

Steps 2–8 start `locked`. When a step's prerequisite(s) clear, flip it to `drafting` (see
"Gate logic" below). Update this file — and re-run the dashboard script — at every status
transition, not just at the end of a step.

## Running each step (the loop)

For the current step, using its entry in `references/step-map.md`:

1. **Gather inputs.** Ask what's listed under "Ask for." If something's missing, use
   the "If missing, suggest" guidance to point the PM at where to find it (a Slack
   channel, a sponsor, a related skill like `jira-setup-and-utilities` for tickets,
   etc.) — don't just say "I need X," help them go get X.
2. **Set step status to `drafting`** in `pdlc-state.json`, regenerate the dashboard
   (no re-`open` — see "Auto-launch" above, this just refreshes the already-open tab).
3. **Invoke the mapped skill** via the `Skill` tool, per the step's "Invoke" line,
   passing the initiative folder as the working directory / output location so all
   artifacts land in one place. Let that skill run its own internal review process —
   don't shortcut it.
4. **Show the resulting draft/preview** back to the PM in this conversation (don't
   just say "done" — summarize what was produced).
5. **Culture-Principle critique.** Using the step's "Culture check" entry, explicitly
   name the relevant principle(s) from `~/.claude/CLAUDE.md`'s Capital One Cultural
   Principles section and call out any gap plainly (e.g. "this draft has no
   measurable success metric — that's a gap against *Destination & Outcome Oriented*").
   Use the full-detail version for strategy/PRD/plan steps (all of these qualify) per
   that file's own scoping rule. Store a short version of this note in the step's
   `culture_note` field for the dashboard.
6. **Gap check.** Before moving to Publish, scan the output against the step's
   expected content (per step-map) and flag anything thin or missing — don't let a
   weak draft slide forward unflagged.
7. **Publish.** Once the PM confirms the draft is ready to distribute: run the Drive
   export (see "Google Drive export" below) to get each output a real link, record
   `outputs[]` (`name`, `drive_link`) in `pdlc-state.json`, set status to `published`,
   and regenerate the dashboard. Tell the PM the output is ready to send to reviewers —
   this app doesn't distribute it for them, that happens outside this chat (email,
   Slack, a meeting).
8. **Feedback (optional).** If the PM comes back with consolidated feedback from
   distributing the output, log it into `feedback[]` (`date`, `from`, `summary`), set
   status to `feedback_uploaded`, and ask whether it needs rework (loop back to step 3
   with status back to `drafting`) or is ready to move to approval.
9. **Approve.** Set status to `awaiting_approval`, then explicitly ask for approval
   per the step's "Gate to next step" criteria — this is a hard stop, not rhetorical.
   Distinguish, where the step-map calls it out, between *the PM approving this draft*
   and *a real stakeholder/leadership sign-off* — don't conflate them, and don't ask
   for who/when if the step-map requires an outside approver's confirmation that hasn't
   actually happened yet. When approval is confirmed, **always ask who approved it and
   when** — both are required fields, not optional — set status to `approved`, log
   `approver`/`date` in `pdlc-state.json` and `approval-tracker.md`'s gate log + event
   history, regenerate the dashboard, then run "Gate logic" below to see what unlocks.
10. **On rejection / edits requested at any point:** stay on this step, incorporate
    feedback, loop back to step 3. Do not advance.

## Google Drive export

Before a step's outputs can move to `published`, get each `.docx`/`.pptx`/`.xlsx` file a
real, clickable Drive link — a bare filename isn't enough for another PM to open it via
`pdlc-hub`. Reuse the `google-drive` skill's own mount-detection and save pattern (the
same one `strategy-deck-builder` and `presentation-builder` already use):
1. Detect the Drive mount per that skill's own instructions.
2. Copy the step's output file(s) into the confirmed Drive location.
3. Capture the resulting Drive URL for each file — this is what goes into
   `outputs[].drive_link`.
If Drive isn't mounted or the export fails, say so plainly and let the PM decide whether
to publish with a filename-only reference (no link) or fix Drive access first — don't
silently skip the link.

## Publish to pdlc-hub

Modeled directly on the `pi-planning` skill's own hub-publish step (Phase P.12) — a
plain `git`/`gh` push using the PM's own existing `gh auth`, no new credential, same
compliance shape. Offer this once a step reaches `published`, `feedback_uploaded`,
`awaiting_approval`, or `approved` (i.e. there's something worth another PM seeing) —
never for a step still `drafting`.

1. If `~/Documents/pm-context/pdlc-hub/` doesn't exist locally yet, clone it:
   ```bash
   git clone https://github.com/cof-sandbox/pdlc-hub.git ~/Documents/pm-context/pdlc-hub
   ```
   (Requires `gh auth status` to already show a valid `github.com` session — if not,
   direct the PM to the `github-setup` skill first.)
2. If it already exists, pull latest to avoid a stale-base commit:
   ```bash
   git -C ~/Documents/pm-context/pdlc-hub pull
   ```
3. Translate `pdlc-state.json` into the hub's schema (`schema/pdlc-plan.schema.json`):
   `initiative_name` → `initiativeName`, `pm_name` → `pmName`, each step's `outputs`
   entries keep `name`/`drive_link` → `driveLink`, `culture_note` → `cultureNote`. Set
   `kind: "new"` on first publish unless the PM says this initiative already existed
   before pdlc-hub (then `"existing"`), and `createdDate` to when the initiative
   actually started (not today, if it's been running a while).
4. Validate before writing — run the hub's own validator:
   ```bash
   python3 ~/Documents/pm-context/pdlc-hub/scripts/validate.py <translated-file.json>
   ```
   Do not proceed to the commit if this reports any error — show the PM the specific
   field(s) and stop.
5. Copy the translated file into the repo's data path and commit+push:
   ```bash
   cp <translated-file.json> ~/Documents/pm-context/pdlc-hub/data/initiatives/<slug>.json
   git -C ~/Documents/pm-context/pdlc-hub add data/initiatives/<slug>.json
   git -C ~/Documents/pm-context/pdlc-hub commit -m "Update <initiative name> PDLC status"
   git -C ~/Documents/pm-context/pdlc-hub push
   ```
   **This pushes to a shared repo other PMs read from — confirm with the PM before the
   push step specifically**, even if they already said yes to "publish" above; a push
   is the irreversible, visible-to-others action.
6. If `git push` fails because someone else pushed first (non-fast-forward), pull +
   re-check for a conflict on the *same* file — `git pull --rebase` then retry the
   push, never force-push to a shared repo.

```
✓ Published: cof-sandbox/pdlc-hub/data/initiatives/<slug>.json
  Other PMs can now see this initiative's status, outputs, and approvals in the
  pdlc-hub app's Existing Product Idea list.

Run the app locally to view/edit: cd ~/Documents/pm-context/pdlc-hub/app && python3 -m http.server 8420
```

`pdlc-state.json` and `approval-tracker.md` stay as the **local working files** during
drafting (chat-session state, resumability); publish is the one-way sync point that
writes the hub's `data/initiatives/<slug>.json` from them, same relationship as
`pi-planning`'s local plan file vs. the hub's `data/teams/<slug>.json`.

## Gate logic

- **Step 1 → 2:** Step 1 `approved` unlocks Step 2.
- **Step 2 → 3, 3 → 4, 4 → 5:** each requires the immediately prior step `approved`.
- **Step 4 is the strategy→PRD gate** — the same one `product-strategy-builder` already
  enforces via `approval-tracker.md`. Do not flip it to `approved` without the PM
  confirming the deck actually cleared its real review forum.
- **Step 5 → 6 and 5 → 7:** both Step 6 and Step 7 unlock together the moment Step 5 is
  `approved`. Tell the PM both are now open and they may work either or both — offer to
  run them in parallel (interleave questions) or one at a time, PM's choice.
- **Step 6 + Step 7 → 8 and → 9:** both Step 8 and Step 9 unlock together the moment
  Steps 6 and 7 are **both** `approved` — neither depends on the other's output
  (`milestone-plan-builder` and `roadmap-builder` both gate on the same PRD/Strategy
  inputs, not on each other). Tell the PM both are now open and they may work either or
  both, same as the Step 6/7 pairing.
- **Step 8 + Step 9 → done:** the "After Steps 8 & 9" next actions (below) wait for
  **both** to be `approved`. If the PM tries to jump there with only one approved, say
  so plainly and hold the gate.
- **Never let the PM skip a gate silently.** If they ask to jump ahead, name the gate
  that's blocking it and ask if they want to proceed anyway anywhere the step-map
  explicitly allows that (it mirrors `product-strategy-builder`'s own "don't silently
  block, don't silently skip" rule) — otherwise hold firm.

## After Steps 8 & 9

Once **both** Step 8 and Step 9 are `approved`, regenerate the dashboard (all 9 steps
green), then ask via
`AskUserQuestion` which of these the PM wants next (multi-select — can be more than one):
- **Create Jira epics/stories** — invoke `jira-setup-and-utilities`, seeded from the
  Step 6 user story workbook. All writes need explicit confirmation.
- **Figma prototype** — use the Figma MCP tools for key flows from the PRD's UX
  sections. Confirm which flows before generating.
- **Stop here** — all documents already live in the initiative folder; just point them
  to it and to the dashboard.

## What NOT to do

- Don't invoke a downstream skill before its gate has actually cleared — even if the
  PM seems eager to move fast. Gates exist because sign-off happens outside this
  conversation.
- Don't silently reinterpret "the PM likes the draft" as "stakeholders approved it."
  These are different things at Steps 4, 5, 6, and 7 specifically — see step-map.
- Don't skip the Culture-Principle critique to save time. It's cheap and it's the
  point of the gate, not a formality.
- Don't let `pdlc-state.json` and `approval-tracker.md` drift out of sync — update
  both at every transition, and regenerate `dashboard.html` every time either changes.
- Don't rebuild functionality any of the six sub-skills already own (docx/pptx/xlsx
  generation, JTBD method, risk tiering, etc.) — invoke them, don't reimplement them.

## Tracking progress

Use `TaskCreate`/`TaskUpdate` with one task per step (9 total) plus a final "post-PRD
next actions" task, so progress is visible across a long session.
