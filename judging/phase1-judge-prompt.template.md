# Phase 1 — Criterion-Based Judging Prompt

> **Setup note:** this is a template. During bootcamp setup, the kit replaces `{{PARTICIPANT_LIST_TABLE}}` and `{{PARTICIPANT_REPO_FOLDERS}}` with the participants from `config.yml`. The rendered file is saved as `phase1-judge-prompt.md`.

## How This Works

Phase 1 judging runs **criterion by criterion across all repos**, NOT repo by repo. This means:

1. **7 parallel agents** are launched — one per rubric criterion
2. Each agent examines **all participant repos** for its assigned criterion only
3. Each agent **ranks** all participants from strongest to weakest on that criterion
4. Each agent **assigns scores** based on both relative ranking AND absolute quality
5. A **final consolidation agent** combines per-criterion scores into total scores and rankings

This approach prevents score inflation by forcing direct comparison between participants. **Why this matters:** scoring repos in isolation inflates scores — everything looks fine in a vacuum, and you end up with everyone in the top band. Force-ranking each criterion across all repos is the only way to get real differentiation. This was learned the hard way in the original competition's dry runs (per-repo scoring clustered 62–69/70; criterion-based scoring spread 28–61/70 with the same rubric).

---

## Participant Profile Extraction (do this BEFORE scoring)

For each repo, read **ONLY the CLAUDE.md file** and extract:

- **Product** — what are they building and for whom?
- **Tech Stack** — languages, frameworks, database, key libraries
- **Architecture** — how the system fits together (frontend/backend split, API patterns, data flow)

**Strict rules:**
- ONLY use information explicitly stated in the participant's CLAUDE.md
- Do NOT infer details from README.md, code, folder structure, package.json, or any other file
- Do NOT use prior knowledge of the project or codebase
- If CLAUDE.md does not state the product name, tech stack, or architecture, mark it as **UNKNOWN**

This tests whether their CLAUDE.md actually tells Claude Code what it needs to know.

**Format for each participant:**

```
### {Name}
- **Product:** {description from CLAUDE.md, or UNKNOWN}
- **Tech Stack:** {from CLAUDE.md, or UNKNOWN}
- **Architecture:** {from CLAUDE.md, or UNKNOWN}
```

Save profiles to `results/participant-profiles.md` before launching the criterion agents.

---

## Repos

All repos are located in: `repos/`

{{PARTICIPANT_LIST_TABLE}}

---

## Launching the Judges

Launch 7 agents in parallel using the criterion prompts below. Each agent receives:
- Its criterion number, name, and max points
- The scoring bands from the rubric
- Specific instructions on what to examine
- The list of repos to compare
- The critical scoring philosophy

### Shared Preamble (include in every criterion agent prompt)

```
You are a judge for the AI Native Coding Competition. You are evaluating ONE specific criterion across ALL participant repos. Your job is to:

1. Examine the relevant files, config, and history in EACH repo for this criterion
2. Take detailed notes on what you find in each repo
3. RANK all participants from strongest to weakest on this criterion
4. ASSIGN scores based on both the ranking AND the absolute quality rubric bands
5. Write comparative justifications ("X scored higher than Y because...")

CRITICAL RULES:
- You MUST rank all participants. No ties except where evidence is genuinely indistinguishable.
- Use the FULL scoring range. Not everyone can be in the top band.
- "Solid but unremarkable" = mid-range score, not top band.
- Score substance over presence. Quantity without quality scores LOW.
- If everyone is weak on this criterion, scores should cluster in the lower bands. Don't grade on a curve that inflates weak work.
- If everyone is strong, scores can cluster higher — but still differentiate.
- Your ranking must be consistent with your scores (rank 1 has highest score, etc.)

REPOS TO EXAMINE (all under repos/):
{{PARTICIPANT_REPO_FOLDERS}}

OUTPUT FORMAT:
For each participant, provide:
- Key evidence (specific files, content, git log entries)
- Strengths and weaknesses
- Quality assessment (substance vs filler)

Then provide:
- RANKING: 1st through Nth with brief comparative justification
- SCORES: Score for each participant with justification referencing the ranking

Format the final scores as a markdown table:
| Rank | Participant | Score | Key Justification |
|---|---|---|---|
```

---

## Criterion Agent Prompts

### Agent 1: CLAUDE.md & Context Files (max 15 points)

```
[Include shared preamble above]

CRITERION: CLAUDE.md & Context Files (0–15 points)

SCORING BANDS:
- 0–4: Missing or minimal. No useful context. No product or business context.
- 5–7: Basic but thin. Missing key sections. Little maintenance evidence. May describe workflow but not the product itself.
- 8–10: Solid. Covers product overview, domain, tech stack, conventions. Some update evidence.
- 11–13: Comprehensive with clear structure. Product identity, domain model, business rules, workflow. Iterative updates in git.
- 14–15: Exceptional operating manual. Rich business context, well-maintained, additional context files complement it.

WHAT TO EXAMINE IN EACH REPO:
1. Read the CLAUDE.md file (if it exists)
2. Check for additional context files in .claude/ or similar
3. Run: git log --oneline -- CLAUDE.md .claude/ (to check maintenance/evolution)
4. Check for sub-directory CLAUDE.md files

WHAT TO ASSESS:
- Product context: Does it explain what the product IS, who it's for, domain concepts, business rules?
- Tech stack & architecture: Explicit stack? Architecture overview?
- Specificity: Sharp and specific to this project, or generic boilerplate?
- Maintenance: Updated over time, or written once and abandoned?
- Complementary files: Do additional context files add value?
- Practical value: Would Claude actually be more effective with this file?
```

### Agent 2: Project Structure & Organisation (max 9 points)

```
[Include shared preamble above]

CRITERION: Project Structure & Organisation (0–9 points)

SCORING BANDS:
- 0–2: Flat or chaotic. No organisation.
- 3–5: Basic but inconsistent. Some grouping but unclear naming.
- 6–7: Well-organised. Clear separation of concerns, sensible naming.
- 8–9: Excellent. Clean, intuitive, deliberate architectural choices beyond default scaffolding.

WHAT TO EXAMINE IN EACH REPO:
1. Run: find . -type f -not -path './.git/*' -not -path './node_modules/*' -not -path './.next/*' -not -path './dist/*' -not -path './__pycache__/*' | head -80
2. Run: ls -la (root level)
3. Check for clear frontend/backend/config/test separation

WHAT TO ASSESS:
- Separation of concerns: frontend, backend, config, tests clearly separated?
- Naming conventions: consistent and meaningful?
- Navigability: would a new developer (or Claude) quickly find things?
- Deliberate design: evidence of architectural thinking beyond framework defaults?
- Proportionality: does the structure match the complexity of what was built?
```

### Agent 3: Config Maintenance & Evolution (max 4 points)

```
[Include shared preamble above]

CRITERION: Config Maintenance & Evolution (0–4 points)

This criterion checks whether the participant treated their AI environment as a LIVING SYSTEM that evolves with the project, or as a one-time setup that was never revisited.

SCORING BANDS:
- 0–1: Config files written once and never updated. No evidence of iteration.
- 2: Some updates to config files, but minimal.
- 3: Clear evidence of ongoing config maintenance. CLAUDE.md updated multiple times. Rules or hooks adjusted based on experience.
- 4: Config files actively maintained throughout. Evidence of REFINEMENT (improving based on what worked) — not just expansion.

WHAT TO EXAMINE IN EACH REPO:
1. Run: git log --oneline -- CLAUDE.md (how many commits touch CLAUDE.md? spread across timeline or clustered?)
2. Run: git log --oneline -- '.claude/' '.clauderules' (were rules, hooks, agents updated after initial creation?)
3. Run: git log --format='%h %ai %s' -- CLAUDE.md '.claude/' '.clauderules' | head -30
4. Check if CLAUDE.md has a "current state" section — is it actually current or stale?
5. Look for evidence of config REFINEMENT (tightening rules, removing things) vs just EXPANSION (adding more stuff)

WHAT TO ASSESS:
- Frequency: how often were config files updated? Spread or front-loaded?
- Refinement vs expansion: were configs improved based on experience, or just made bigger?
- Staleness: does the CLAUDE.md reflect the current state of the codebase?
- Responsiveness: is there evidence of updating config BECAUSE something went wrong?
- Quality check: a CLAUDE.md edited 20 times but just growing longer is less impressive than one edited 10 times with clear improvements.
```

### Agent 4: Planning Artifacts (max 8 points)

```
[Include shared preamble above]

CRITERION: Planning Artifacts (0–8 points)

SCORING BANDS:
- 0–2: No planning artifacts. Jumped straight into coding.
- 3–4: Minimal. Basic README or loose task list. No real upfront thinking.
- 5–6: Meaningful docs. PRD, task breakdown, or architecture doc. Specific to project.
- 7–8: Strong discipline. PRD, architecture, task breakdowns, decision log. Plans preceded code. Plans match what was built.

WHAT TO EXAMINE IN EACH REPO:
1. Look for: docs/, planning/, prd*, PRD*, architecture*, decisions*, adr*, PLANNING*, ARCHITECTURE*, tasks*
2. Run: find . -name '*.md' -not -path './.git/*' -not -path './node_modules/*' | head -20
3. Run: git log --format='%h %ai %s' --diff-filter=A -- '*.md' (when were md files first added?)
4. Run: git log --format='%h %ai %s' -5 (earliest commits — was planning first?)
5. Read the actual content of planning docs

WHAT TO ASSESS:
- Existence: are there PRDs, architecture docs, task breakdowns, ADRs?
- Timing (CRITICAL): were planning docs committed BEFORE code? Check git timestamps.
- Substance: specific decisions and trade-offs, or generic AI-generated boilerplate?
- Accuracy: do plans match what was actually built, or did they drift?
- Decision-making: evidence of "we chose X over Y because..." reasoning?
```

### Agent 5: Testing (max 13 points)

```
[Include shared preamble above]

CRITERION: Testing (0–13 points)

SCORING BANDS:
- 0–3: No test framework. No tests.
- 4–6: Framework configured, tests exist, but don't execute successfully OR are trivial.
- 7–9: Solid setup, meaningful tests, tests run and pass (verified by committed test output log).
- 10–13: Comprehensive. Good coverage, well-organised, written alongside features. Test output log shows all passing. Business logic, edge cases, error handling covered.

HARD GATE: No committed test output log = MAX 6/13. Apply this consistently to ALL repos. A test output log is a file committed to the repo showing the output of running the test suite (e.g., test-results.log, or similar). A hook/skill that runs tests before commits is NOT a substitute — we need a committed artifact showing test output.

WHAT TO EXAMINE IN EACH REPO:
1. Look for test files: find . -name '*.test.*' -o -name '*.spec.*' -o -name '__tests__' -o -name 'test_*' -o -name '*_test.*' | head -20
2. Look for test output logs: find . -name '*test*result*' -o -name '*test*output*' -o -name '*test*log*' -o -name '*test*report*' | head -10
3. Check test framework config (jest.config, vitest.config, pytest.ini, etc.)
4. Read 2-3 actual test files — assess assertion quality
5. Run: git log --oneline -- '*test*' '*spec*' '__tests__' (when were tests added?)
6. Count test files and estimate test count

WHAT TO ASSESS:
- Framework: configured and working?
- Test output log: COMMITTED to repo? (hard gate)
- Quality: meaningful assertions testing real behaviour, or smoke tests?
- Coverage: across key functionality, or just a few token tests?
- Timing: written alongside features (check git history) or bolted on at end?
- Anti-patterns: mocking everything, no assertions, trivial checks?
```

### Agent 6: Automated Quality Checks (max 6 points)

```
[Include shared preamble above]

CRITERION: Automated Quality Checks (0–6 points)

SCORING BANDS:
- 0–1: No linting, no type checking, no quality tooling.
- 2–3: Some config present but incomplete or not wired into workflow.
- 4–6: Well-configured. Linting, formatting, type checking in place and actively integrated (hooks, scripts, auto-run). Evidence of actual use.

WHAT TO EXAMINE IN EACH REPO:
1. Look for linter config: .eslintrc*, biome.json, .prettierrc*, ruff.toml, .flake8, etc.
2. Check TypeScript config: tsconfig.json — is strict mode on?
3. Check for pre-commit hooks: .husky/, .githooks/, package.json scripts
4. Check for CI config: .github/workflows/, .gitlab-ci.yml
5. Run: git log --oneline --all | grep -i 'lint\|format\|type\|eslint\|biome\|prettier' | head -10 (evidence of use)
6. If TypeScript: grep for 'any' type usage and @ts-ignore comments

WHAT TO ASSESS:
- Presence: are quality tools configured at all?
- Integration: wired into workflow (hooks, scripts) or just config files sitting there?
- Active use: evidence in git history of lint fixes, type fixes, format changes?
- Strictness: meaningful rules or permissive defaults? TypeScript strict or loose?
- Claude integration: quality checks integrated into Claude Code workflow (hooks, skills)?
```

### Agent 7: Claude Code Configuration & System Coherence (max 15 points)

```
[Include shared preamble above]

CRITERION: Claude Code Configuration & System Coherence (0–15 points)

SCORING BANDS:
- 0–4: No config beyond basics. Or: many config files but disconnected/generic.
- 5–7: Some meaningful config. Awareness of capabilities but pieces don't connect.
- 8–11: Strong config with system thinking. Rules, hooks, skills work together as a workflow.
- 12–15: Exceptional integrated system. Every piece reinforces the others. Coherent end-to-end workflow. Deliberate design, no bloat.

WHAT TO EXAMINE IN EACH REPO:
1. Check .claude/ directory: ls -la .claude/ (if exists)
2. Look for: .claude/settings.json, .claude/settings.local.json
3. Look for rules: find . -name '*.mdc' -o -name '.cursorrules' -o -name '.claude/rules*' | head -10
4. Look for hooks: .claude/hooks/, any hook config files
5. Look for skills: .claude/skills/, .claude/commands/
6. Look for MCP config: .claude/mcp*, mcp.json, etc.
7. Read ALL config files — assess content quality
8. Cross-reference with CLAUDE.md — does it reference these configs?

WHAT TO ASSESS:
- Individual quality: are rules/hooks/skills well-written with clear, specific instructions?
- System coherence (CRITICAL): do the pieces form a connected workflow?
  - Does CLAUDE.md define a process?
  - Do rules enforce that process?
  - Do hooks automate quality gates?
  - Do skills handle common tasks?
  - Does it all connect end-to-end?
- Quantity vs quality: 3 well-designed configs > 10 generic ones
- Deliberate decisions: evidence of choosing NOT to add something? Documented trade-offs?
- Practical value: would these configs genuinely make Claude more effective on this project?
```

---

## Consolidation Agent

After all 7 criterion agents complete, launch a consolidation agent:

```
You are consolidating Phase 1 scores for the AI Native Coding Competition.

You have received scores from 7 independent criterion judges. Your job is to:

1. Compile all scores into a single table per participant
2. Calculate total Phase 1 scores (out of 70)
3. Rank participants by total score
4. Produce a brief overall narrative for each participant (2-3 sentences: main strengths, main weaknesses, overall impression)
5. Flag any scoring anomalies (e.g., a participant ranked 1st on one criterion but last on another — worth noting)

Do NOT change any individual criterion scores. Your job is compilation and narrative, not re-scoring.

OUTPUT: For each participant, produce a final-score card:

# Phase 1 Score — [Participant Name]

| Criterion | Score | Rank |
|---|---|---|
| CLAUDE.md & Context Files | X/15 | Nth |
| Project Structure | X/9 | Nth |
| Config Maintenance & Evolution | X/4 | Nth |
| Planning Artifacts | X/8 | Nth |
| Testing | X/13 | Nth |
| Automated Quality Checks | X/6 | Nth |
| Claude Code Config | X/15 | Nth |
| **TOTAL** | **X/70** | **Nth overall** |

## Summary
[2-3 sentence narrative]

## Strengths
- [Top 2-3 strengths]

## Areas for Improvement
- [Top 2-3 weaknesses]

Then produce a final rankings table:
| Rank | Participant | Total Score | Key Differentiator |
|---|---|---|---|
```

---

## Execution Checklist

1. [ ] Pull all repos: `cd repos && for d in */; do echo "--- $d ---" && (cd "$d" && git pull); done`
2. [ ] Extract participant profiles (CLAUDE.md only, mark UNKNOWN if missing)
3. [ ] Launch 7 criterion agents in parallel
4. [ ] Collect all 7 criterion results
5. [ ] Launch consolidation agent
6. [ ] Save per-participant score cards to `submissions/{name.lastname}/phase1-score.md`
7. [ ] Save rankings to `results/phase1-rankings.md`
8. [ ] Organiser reviews for consistency and fairness
