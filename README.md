# AI Coding Bootcamp Kit

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A reusable kit for running an intensive, week-long AI-native coding bootcamp for your engineering team. The bootcamp is structured as a friendly competition — but the real point is the learning. By the end, every participant has hands-on experience setting up a properly tuned AI-native development environment.

Drop this folder into a Cowork project (or any Claude Code workspace), tell Claude to set it up, and you have a ready-to-run programme with briefing, rubric, judging prompts, and a clear day-by-day playbook.

The kit is based on a real, run-twice programme. The structure, rubric, and surprise feature have all been battle-tested.

---

## What This Tests

This is a competition that evaluates how well developers set up and use **AI-native development environments** — not the quality of the product they build. Participants build the same product (a JIRA-lite issue tracker) so judging can focus on:

- CLAUDE.md and context files
- Project structure and organisation
- Git history (commit frequency, message quality)
- Testing setup and coverage
- Planning artifacts (PRDs, task breakdowns, ADRs)
- CI / linting / type checking
- Claude Code configuration (rules, skills, hooks, agents)
- How effectively the environment supports building a new feature under time pressure

Scoring is **70/30**: 70% on the environment they build over the week, 30% on a "surprise feature" dropped at the end.

---

## Quick Start

```bash
git clone https://github.com/johnfagan/ai-coding-bootcamp-kit.git
cd ai-coding-bootcamp-kit
```

Then open the folder in Cowork (or any Claude Code workspace).

You have two options for setup. Both end up in the same place — pick whichever you prefer.

### Option A — Interactive setup (recommended)

1. Open this folder in Cowork (or any Claude Code workspace)
2. Tell Claude: **"Set up the bootcamp."**
3. Claude reads the `CLAUDE.md` in this folder, sees there's no `config.yml`, and walks you through setup — asking for participants, dates, repo locations, ranking style, etc.
4. Claude writes `config.yml` and renders all the templated files (`competition-brief.md`, `phase1-judge-prompt.md`, etc.)
5. You review the generated brief, tweak anything you want, and share with the team

### Option B — Manual setup

1. Copy `config.example.yml` to `config.yml`
2. Fill in your values (participant names, dates, repo URLs, etc.)
3. In each `.template.md` file, replace `{{PLACEHOLDERS}}` with the corresponding values from `config.yml`, and save without the `.template` suffix (e.g., `competition-brief.template.md` → `competition-brief.md`)
4. Open in Claude Code / Cowork. Claude will use the populated files as the operating manual

---

## Folder Layout

```
ai-coding-bootcamp-kit/
├── README.md                              ← You are here
├── CLAUDE.md                              ← Master operating manual + setup logic
├── config.example.yml                     ← Template config — copy to config.yml
├── briefing/
│   ├── competition-brief.template.md      ← Brief to share with participants
│   └── product-spec.md                    ← JIRA-lite spec (generic)
├── judging/
│   ├── rubric.md                          ← 70/30 scoring rubric
│   ├── phase1-judge-prompt.template.md    ← Force-rank judging prompt
│   ├── phase2-judge-prompt.md             ← Phase 2 judging prompt
│   └── surprise-feature.md                ← Saved Filters spec
├── repos/                                 ← Clone participant repos here for judging
├── submissions/                           ← Per-participant score cards land here
└── results/                               ← Final rankings and summary
```

---

## The Workflow at a Glance

| When | What you do |
|---|---|
| Before kickoff | Run setup. Share the brief with the team. Ask each participant to create a repo and invite you. |
| Build week | Participants build using Claude Code in terminal only. Encourage 2–3 days of Anthropic training before they start. |
| ~Friday mid-week | Pull all repos. Run a dry-run audit. Send each participant **one** personalised hint about their biggest weak spot. (Don't share scores or ranks.) |
| Day before deadline | Optional: one final hint per participant. |
| Last day | Drop the **surprise feature** spec (`judging/surprise-feature.md` — Saved Filters). Issue fresh API keys to participants if you want to track cost-to-build. They record the build with asciinema on a feature branch called `feature/saved-filters`. |
| ~24h after spec drops | Phase 2 deadline. Pull the recordings + branches. |
| After deadline | Run Phase 1 force-ranked judging across all repos (criterion-by-criterion in parallel — see `judging/phase1-judge-prompt.template.md`). Run Phase 2 judging from recordings + branch diffs + API costs. Combine into final scores. |
| Wrap-up | Publish rankings (we recommend top 3 only — see "Ranking style" below). Run a Show & Tell where each participant demos and shares one lesson learned. |

The CLAUDE.md walks Claude through each of these steps when you ask.

---

## Customisation Points

These are the things you'll want to set / tweak — all driven from `config.yml`:

- **Programme name** (the kit ships as "AI Native Coding Competition" but you can rename — the participant-facing brief still calls it a competition because that framing motivates participation)
- **Dates** (start, mid-week tip day, Phase 1 deadline / Phase 2 spec drop, Phase 2 deadline)
- **Participants** (names, repo URLs, optional notes)
- **Tools / channel of communication** (Slack, Teams, etc. — only used in the participant brief)
- **Ranking style** — recommended: only publish top 3 publicly. Optionally award per-dimension callouts (best CLAUDE.md, best test setup, most efficient build) so more people get a positive callout.
- **Prize structure** (optional — the kit is designed to work just as well with no prize money; the leaderboard is the motivator)
- **Tracking cost-to-build?** If yes, you'll need a way to issue fresh API keys for Phase 2; if no, you can skip the cost dimension and re-weight Phase 2.
- **Tech stack constraint** — kit defaults to "any tech stack, participant's choice"; you can constrain if you prefer (e.g., "TypeScript only").

The product spec (JIRA-lite) and the surprise feature spec (Saved Filters) are designed to work across any tech stack and don't need changes.

---

## What This Kit Does Not Do

- It does not run anything automatically. Claude is the operator — you tell it what stage you're at and it does the work.
- It does not host repos or recordings. Participants use whatever Git provider you use (GitHub, GitLab, Bitbucket).
- It does not track API costs for you. If you want cost-to-build scoring, you need to issue fresh API keys per participant for Phase 2 and read the totals from your provider's console.
- It does not decide who's a winner. The judging output is a ranked scorecard with justifications — you're the final arbiter on edge cases or disputes.

---

## Origin

This kit was distilled from a competition run twice in 2026 across an 8-person engineering team. The judging pipeline (criterion-by-criterion force-ranking) was developed after a per-repo isolated approach inflated scores. The surprise feature (Saved Filters) was chosen because it's cross-cutting (data model + API + UI), works in any stack, and was unimplemented across all repos at the time of the competition.

If you adapt the kit and learn things, edit the rubric and prompts. They're meant to evolve.
