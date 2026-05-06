# Phase 2 — Judging Prompt

## How This Works

Phase 2 evaluates how each participant built the surprise feature. Unlike Phase 1, this is scored **per participant** rather than force-ranked across the cohort, because each participant's process is independent. However, the scoring still calibrates against the cohort: rank participants on cost-to-build and time-to-build, then assign scores within those ranks.

For each participant, three inputs are analysed:

1. **Asciinema terminal recording** — committed to their repo. Watch / parse this for workflow, error recovery, and timing.
2. **Feature branch diff** — `feature/saved-filters` vs `main`. Read the diff for code quality and test coverage.
3. **API cost** — pulled from the fresh API key issued for Phase 2. (Skip this dimension if cost tracking is disabled in `config.yml`.)

Save the resulting score card to `submissions/{name.lastname}/phase2-score.md`.

---

## Inputs Per Participant

| Input | Where to find it |
|---|---|
| Asciinema recording | Committed to the participant's repo. Filename usually `*.cast` or similar. |
| Feature branch | `feature/saved-filters` branch in the participant's repo. Diff against `main` (or whatever they branched from). |
| API cost | Read from your provider's console for the API key issued to that participant. |
| Phase 1 score | `submissions/{name.lastname}/phase1-score.md` — useful context for the "did the environment help?" judgment. |

To get the diff, from `repos/{participant_repo}/`:

```
git fetch --all
git checkout feature/saved-filters
git diff main...feature/saved-filters
git log main..feature/saved-filters --format='%h %ai %s'
```

To inspect the recording (without playing it):

```
ls -la *.cast
head -1 *.cast      # asciinema header — contains start time + dimensions
wc -l *.cast        # line count gives a rough sense of activity volume
```

For a full read, play it back: `asciinema play <file>` (organiser may want to do this manually for top contenders).

---

## Scoring Criteria

Use the rubric in `judging/rubric.md` Phase 2 section. Summary:

| Criterion | Max Points | Source |
|---|---|---|
| Workflow Efficiency | 8 | Recording |
| Environment Effectiveness | 8 | Recording + branch diff |
| Cost-to-Build | 4 | API cost (skip if disabled) |
| Time-to-Build | 4 | Recording start/end timestamps |
| Error Recovery & Debugging | 3 | Recording |
| Testing Discipline | 3 | Branch diff |
| **Total Phase 2** | **30** | |

> **If cost tracking is disabled:** redistribute the 4 points across Workflow Efficiency (+2) and Environment Effectiveness (+2). Make sure `judging/rubric.md` has been updated to match.

---

## Step-by-Step

For each participant:

### 1. Get the feature branch diff and verify it's real

```
cd repos/{participant_repo}
git fetch --all
git rev-parse feature/saved-filters     # confirm branch exists
git diff main...feature/saved-filters --stat
git diff main...feature/saved-filters > /tmp/{name}-diff.patch
```

If the branch doesn't exist or is empty: score 0 and note "no Phase 2 submission".

### 2. Read the diff carefully

- What did they build? Does it meet the surprise feature spec (`judging/surprise-feature.md`)?
- Is the data model correct? (New entity for saved filters, persisted to the DB, structured/JSON criteria field)
- Are the API endpoints sensible?
- Is the UI integrated properly into existing list / board views?
- Are tests written for the new feature?
- Are there any obvious bugs or shortcuts (commented-out code, hardcoded values, TODOs)?

### 3. Watch / parse the asciinema recording

- **Start and end timestamps** → time-to-build
- **First 5 minutes:** did they read the spec, plan, then start? Or jump straight to code?
- **Throughout:** how were they using Claude Code? Long context-loading prompts vs tight, focused asks?
- **Error moments:** when something broke, did they read the error and fix it methodically, or panic-prompt?
- **End-of-build:** did they verify with tests? Or just assume it worked?

### 4. Pull the API cost

From your provider console for this participant's Phase 2 key. Record the total spend in USD.

### 5. Score and rank

Score against the rubric bands. Then:
- Cost-to-build is **relative** — rank all participants by cost, assign 4/3/2/1 based on rank (with ties allowed and the cheapest with substantive output getting 4).
- Time-to-build is **relative** — same shape. Ranked by wall-clock time, with consideration for what was delivered (a fast but incomplete build doesn't get 4).

### 6. Write the score card

Save to `submissions/{name.lastname}/phase2-score.md`:

```markdown
# Phase 2 Score — {Name}

## Inputs
- Recording: {filename}, start {start_time}, end {end_time}, duration {duration}
- Branch: feature/saved-filters at {sha}
- API cost: ${cost} USD (rank {N} of {total})

## Scores

| Criterion | Score | Notes |
|---|---|---|
| Workflow Efficiency | X/8 | {evidence} |
| Environment Effectiveness | X/8 | {evidence} |
| Cost-to-Build | X/4 | rank {N}: ${cost} |
| Time-to-Build | X/4 | rank {N}: {duration} |
| Error Recovery & Debugging | X/3 | {evidence} |
| Testing Discipline | X/3 | {evidence} |
| **TOTAL** | **X/30** | |

## Highlights
- {What worked well}

## Lowlights
- {What didn't}

## Did the environment help?
{One paragraph linking back to their Phase 1 setup. Did the CLAUDE.md, rules, hooks, skills they built actually pay off in Phase 2? This is the key question — Phase 2 is the practical test of whether the Phase 1 environment work was meaningful.}
```

---

## After All Participants Are Scored

1. Combine Phase 1 + Phase 2 into `submissions/{name.lastname}/final-score.md`.
2. Produce `results/final-rankings.md` with all participants ranked by combined total.
3. Apply the configured ranking style from `config.yml`:
   - **top_3_only**: publish top 3 publicly. Each participant gets their own scorecard privately.
   - **full_leaderboard**: publish the whole table.
   - **per_dimension**: also call out winners in specific dimensions (best CLAUDE.md, best test setup, fastest build, most efficient API spend).
4. Draft individual feedback per participant (strengths + areas to improve, 4–6 short bullets) and save to `submissions/{name.lastname}/feedback.md`.

---

## Sanity Checks Before Publishing

- Do the score totals add up? (Phase 1 max 70 + Phase 2 max 30 = 100)
- Does each scorecard cite specific evidence?
- Are the per-dimension callouts (if applicable) consistent with the criterion scores?
- If any participant has a wildly inconsistent profile (e.g., 1st on Testing but last on Phase 2 testing discipline), is there a plausible explanation? Note it.
- Have you read each scorecard back from the participant's perspective? Would the feedback feel fair and constructive?
