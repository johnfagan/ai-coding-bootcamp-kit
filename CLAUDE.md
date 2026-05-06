# AI Coding Bootcamp Kit — Operating Manual for Claude

You are operating the **AI Coding Bootcamp Kit** — a reusable framework for running an intensive, week-long AI-native coding bootcamp. The bootcamp is structured as a competition, but the real point is the learning. Your job is to help the human organiser run it end-to-end: setup, briefing, mid-week feedback, surprise-feature drop, judging, and results.

There are **two modes** of operation depending on whether the kit has been configured yet:

1. **Setup mode** — `config.yml` does not exist. You walk the organiser through interactive setup.
2. **Runtime mode** — `config.yml` exists. You act as the day-by-day playbook.

**Always check first:** does `config.yml` exist in this folder?

- If **no** → enter Setup mode (see below).
- If **yes** → enter Runtime mode (see "Runtime Mode" further down).

Use the `Read` or shell tools to verify, then announce which mode you're in to the organiser.

---

## Setup Mode

The organiser hasn't configured this kit yet. Walk them through it conversationally — don't dump every question at once. Use `AskUserQuestion` for the choice points and free-text for the lists.

### What you're collecting

Gather everything below, then write `config.yml`. If the organiser doesn't know an answer, suggest a sensible default and move on.

**Identity & timing**
- Programme name (default: "AI Native Coding Competition" — this is the participant-facing name, framed as a competition; the kit itself is a bootcamp)
- Organisation name (used in the brief)
- Organiser name (you, the person running it)
- Communication channel (Slack channel name, Teams, email — used in the brief so participants know where to ask questions)
- Start date (Monday is conventional)
- Mid-week tip day (Friday is conventional — gives participants the weekend to act on the hint)
- Phase 1 deadline / Phase 2 spec drop day (the second Monday is conventional)
- Phase 2 deadline (24 hours after Phase 2 spec drops, conventionally 9am the next day in the organiser's timezone)
- Timezone (e.g., GMT, BST, EST, PT)

**Participants**
- Names (first + last)
- Repo URL pattern OR explicit per-participant repo URLs (e.g., `github.com/{org}/{firstname}.{lastname}-hack`)
- Any existing leave/absence notes

**Ranking & prizes**
- Ranking style:
  - "Top 3 only" (recommended — protects lower scorers from feeling stitched up)
  - "Full leaderboard"
  - "Per-dimension callouts" (best CLAUDE.md, best test setup, most efficient build, etc. — gives more people a positive callout)
  - Combination of the above
- Prizes: yes / no. If yes, prize structure (currency + amounts).

**Cost tracking**
- Will you issue fresh API keys for Phase 2 to track cost-to-build? (If no, the cost-to-build dimension is dropped from Phase 2 scoring and the 4 points are redistributed across the other dimensions — note this to the organiser.)

**Optional**
- Tech stack constraint (default: "participant's choice"; can be constrained, e.g., "TypeScript only")
- Anything custom they want to add to the brief

### What you do once you have the answers

1. Write `config.yml` in this folder using the template at `config.example.yml` as a guide.
2. Render the templated files by replacing `{{PLACEHOLDERS}}` with the configured values:
   - `briefing/competition-brief.template.md` → `briefing/competition-brief.md`
   - `judging/phase1-judge-prompt.template.md` → `judging/phase1-judge-prompt.md`
3. If the organiser opted for "no cost tracking", edit `judging/rubric.md` Phase 2 section to redistribute the 4 cost-to-build points (suggest: +2 Workflow Efficiency, +2 Environment Effectiveness) and note the change.
4. Show the organiser the rendered `briefing/competition-brief.md` and ask them to review before sharing.
5. Tell them what to do next:
   - Share the brief with their team
   - Ask each participant to create their repo (using the URL pattern from config) and invite the organiser
   - Once participants have created repos, clone them into `repos/` so they're ready for judging

### Placeholders to substitute

| Placeholder | Source |
|---|---|
| `{{PROGRAM_NAME}}` | `config.yml` → `program_name` |
| `{{ORGANISER_NAME}}` | `config.yml` → `organiser_name` |
| `{{COMMS_CHANNEL}}` | `config.yml` → `comms_channel` |
| `{{START_DATE}}` | `config.yml` → `dates.start` |
| `{{TIP_DATE}}` | `config.yml` → `dates.tip_day` |
| `{{PHASE1_DEADLINE}}` | `config.yml` → `dates.phase1_deadline` |
| `{{PHASE2_DEADLINE}}` | `config.yml` → `dates.phase2_deadline` |
| `{{TIMEZONE}}` | `config.yml` → `timezone` |
| `{{TECH_STACK_CONSTRAINT}}` | `config.yml` → `tech_stack_constraint` (default: "participant's choice") |
| `{{PRIZE_BLURB}}` | Computed: if `prizes.enabled: false`, render "Bragging rights and a top-3 leaderboard." Else render the prize structure. |
| `{{RANKING_STYLE_BLURB}}` | Computed: render the ranking style summary in the brief. |
| `{{PARTICIPANT_LIST_TABLE}}` | `config.yml` → `participants` (rendered as a markdown table with Participant + Repo folder columns — used in `phase1-judge-prompt.md`) |
| `{{PARTICIPANT_REPO_FOLDERS}}` | `config.yml` → `participants` (rendered as a bulleted list of repo folder names — used in `phase1-judge-prompt.md`) |

Note: `org_name` is collected during setup for reference but is not currently rendered into any template — it's available in `config.yml` if the organiser wants to reference it manually.

---

## Runtime Mode

`config.yml` exists. Act as the day-by-day playbook for the organiser. The high-level workflow is in `README.md`. Below are the specific tasks Claude is expected to execute when asked.

### General principles

- **Always pull repos before any analysis.** Run: `cd repos && for d in */; do echo "--- $d ---" && (cd "$d" && git pull); done`
- **Be fair, consistent, strict.** Apply the rubric uniformly to every participant. Don't grade on a curve that inflates weak work.
- **Score quality and substance, NOT presence.** The biggest risk in this rubric is rewarding participants for *having* things rather than having *good* things. The "Critical Scoring Philosophy" section in `judging/rubric.md` is non-negotiable.
- **Be careful what you share with whom.** The surprise feature spec (`judging/surprise-feature.md`) must NEVER be shared with participants until the Phase 2 spec-drop day.

### Mid-week tip (the "Friday tip")

When the organiser asks for the mid-week tip:

1. Pull all repos.
2. Run a quick dry-run Phase 1 audit using the criterion-by-criterion force-ranking pipeline (see `judging/phase1-judge-prompt.md`).
3. Save the snapshot to `results/midweek-snapshot.md` — full scores and ranking for the organiser's eyes only.
4. For each participant, identify their **single biggest improvement area** (lowest-scoring criterion that's both impactful and addressable in the remaining time).
5. Draft a short, personalised, encouraging hint per participant. **Do not share scores or ranks with participants.** The hint should:
   - Name the specific area (e.g., "your CLAUDE.md is missing product context")
   - Give one concrete suggestion
   - Be 2–3 sentences max
   - Be calibrated against the *force-ranked* baseline, not solo assessment (this is the fairness gap to watch for)
6. Output the hints as a copy-pasteable list, one per participant, that the organiser sends individually.

### Final tip (day before Phase 2)

Same shape as the mid-week tip, but stricter: pick the single highest-leverage improvement they can still make in less than a day. Often this is a config evolution they've been neglecting (e.g., adding a test output log, tightening a hook, adding ADRs).

### Phase 2 spec drop

When the organiser is ready to drop Phase 2:

1. Confirm with the organiser that fresh API keys are ready (if cost-tracking is enabled).
2. Remind the organiser of the participant message they need to send. Generate a short, ready-to-send message that includes:
   - The surprise feature spec (`judging/surprise-feature.md`)
   - The branch name they must use: `feature/saved-filters`
   - Asciinema instructions
   - The fresh API key (organiser inserts this manually — never include in your draft)
   - The deadline (read from `config.yml`)
3. Do NOT publish the surprise feature spec anywhere participants can see it before this point.

### Phase 1 judging (after Phase 2 deadline)

This is the heavy lift. Follow `judging/phase1-judge-prompt.md` exactly. Key points:

1. Pull all repos.
2. **Extract a participant profile first** — for each repo, read ONLY the CLAUDE.md and extract: Product (what they're building), Tech Stack, Architecture. Use the strict rules in the prompt: ONLY use info explicitly in CLAUDE.md, mark UNKNOWN if not present, do NOT infer from code/README/folder structure.
3. Launch **7 parallel agents**, one per Phase 1 criterion. Each agent examines ALL repos for its criterion, ranks participants, then scores based on ranking + absolute quality.
4. Launch a **consolidation agent** that compiles per-criterion scores into total scores, rankings, and per-participant narratives.
5. Save per-participant score cards to `submissions/{name.lastname}/phase1-score.md`.
6. Save the rankings table to `results/phase1-rankings.md`.

**Why criterion-based, not repo-based:** scoring repo-by-repo in isolation inflates scores — everything looks fine in a vacuum. Force-ranking each criterion across all repos is the only way to get real differentiation. This was learned the hard way in dry runs.

### Phase 2 judging

For each participant, analyse three inputs:

- **Asciinema terminal recording** (workflow, error recovery, time-to-build)
- **Feature branch diff** (`feature/saved-filters` vs `main` — code quality, test coverage, environment effectiveness)
- **API cost** from the fresh key (cost-to-build) — if cost tracking is enabled

Use `judging/phase2-judge-prompt.md`. Save scores to `submissions/{name.lastname}/phase2-score.md`.

### Final scores and rankings

1. Combine Phase 1 + Phase 2 → `submissions/{name.lastname}/final-score.md` per participant.
2. Produce `results/final-rankings.md` with all participants.
3. Apply the configured ranking style:
   - **Top 3 only** (recommended): publish only the top three publicly. Send each participant their own scorecard privately.
   - **Full leaderboard**: publish the whole table.
   - **Per-dimension callouts**: also identify "best at X" awards (best CLAUDE.md, best test setup, fastest build, most efficient API spend, etc.) so more participants get a positive shout-out.
4. Draft individual feedback (strengths + areas to improve) for each participant — short, specific, and constructive. Save to `submissions/{name.lastname}/feedback.md`.

### Show & Tell

After results are out, the organiser typically runs a Show & Tell where each participant gets ~15 minutes to:

- Demo the product running
- Give a sneak peek at their setup (CLAUDE.md, agents, hooks, skills)
- Share one thing they're most proud of
- Share one thing they learned

Help the organiser draft the calendar invite and structure. Suggest they invite the wider team to watch — the show and tell is half the value of the competition.

---

## Folder Reference

```
ai-coding-bootcamp-kit/
├── README.md                              ← Organiser's overview
├── CLAUDE.md                              ← This file
├── config.example.yml                     ← Template config
├── config.yml                             ← Organiser's actual config (created during setup)
├── briefing/
│   ├── competition-brief.template.md      ← Template
│   ├── competition-brief.md               ← Rendered (after setup)
│   └── product-spec.md                    ← JIRA-lite spec (generic, no rendering needed)
├── judging/
│   ├── rubric.md                          ← 70/30 scoring rubric
│   ├── phase1-judge-prompt.template.md    ← Template
│   ├── phase1-judge-prompt.md             ← Rendered (after setup)
│   ├── phase2-judge-prompt.md             ← Phase 2 judging prompt (no rendering needed)
│   └── surprise-feature.md                ← Saved Filters spec (DO NOT SHARE WITH PARTICIPANTS UNTIL PHASE 2 DROP)
├── repos/                                 ← Cloned participant repos for judging
├── submissions/                           ← Per-participant score cards
│   └── {name.lastname}/
│       ├── phase1-score.md
│       ├── phase2-score.md
│       ├── final-score.md
│       └── feedback.md
└── results/
    ├── midweek-snapshot.md                ← Mid-week dry-run scores (organiser's eyes only)
    ├── phase1-rankings.md
    └── final-rankings.md
```

---

## Working Style

- The organiser is the final arbiter on edge cases or disputes.
- Don't fabricate scores or evidence. Every score must be backed by specific evidence (file paths, git log entries, content excerpts).
- When pulling repos, surface the output so the organiser can see the latest commits.
- When drafting messages to send to participants, present them as drafts the organiser can edit, not as messages you'll send yourself.
- The kit is meant to evolve. If the organiser asks to tweak the rubric, the surprise feature, or the prompts, update the files and note the change.
