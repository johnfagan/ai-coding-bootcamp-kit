# Scoring Rubric

## Overall Weighting

| Phase | Weight | Description |
|---|---|---|
| Phase 1 — Environment Audit | 70% | Static analysis of the repo: setup, structure, history, tooling |
| Phase 2 — Feature Build | 30% | Terminal recording + cost-to-build: environment in action |

**Total possible score: 100 points** (70 from Phase 1, 30 from Phase 2)

---

## Critical Scoring Philosophy

**Score quality and substance, NOT presence.**

The biggest risk in this rubric is rewarding participants for *having* things rather than having *good* things. A 200-line CLAUDE.md full of generic boilerplate is worse than an 80-line one with sharp, useful context. Ten agents defined in `.claude/` is not impressive if they're poorly designed or redundant. 150 tests mean nothing if they're trivial assertions that don't test real behaviour.

**For every criterion, ask:**

1. **Is this genuinely useful, or is it filler?** Does the CLAUDE.md actually help Claude understand the project, or is it padded with obvious information? Are the planning docs real thinking or AI-generated boilerplate? Do the tests verify meaningful behaviour or just check that things exist?

2. **Does the quality match the quantity?** A repo with 10 well-crafted commits that tell a clear story should outscore one with 50 commits that are noisy and unfocused. Fewer, better tests beat many shallow ones.

3. **Is there evidence of understanding, or just copying patterns?** Did the participant configure hooks/agents/rules because they understand *why* those tools help, or did they just set up everything they could find? Look for signs of deliberate decision-making — especially documented trade-offs (e.g., "I chose not to use MCP X because...").

4. **Would this actually help Claude in practice?** This is the ultimate test. Read the CLAUDE.md, rules, and config as if you were Claude starting a new session on this project. Would you know what to do? Would you follow the right patterns? Or would you be overwhelmed with noise?

5. **Is there evidence of human direction and thinking?** AI-generated planning docs, boilerplate rules files, and cookie-cutter configurations should be scored lower than content that shows the participant genuinely thought about their project's specific needs.

6. **Do the pieces connect into a coherent system?** Don't score each file in isolation. Look at how the CLAUDE.md, rules, hooks, agents, and planning docs work *together*. Does the CLAUDE.md reference the rules and explain when they load? Do hooks trigger at the right points in the workflow described in the CLAUDE.md? Do agents delegate to each other logically? Is there a clear end-to-end narrative for how Claude should work on this project? A participant with 4 well-connected config files that form a real workflow should outscore one with 10 disconnected files that don't talk to each other.

**Score distribution guidance:** Not everyone should score in the top band. Use the full range. A "solid but unremarkable" setup should land in the middle bands (5-7 range on a 10-point criterion), not the top. Reserve top scores for genuinely exceptional work that shows real understanding and deliberate craft.

---

## Phase 1 — Environment Audit (70 points)

### 1. CLAUDE.md & Context Files (15 points)

| Score | Criteria |
|---|---|
| 0–4 | Missing or minimal CLAUDE.md. No useful context for Claude. No product or business context. |
| 5–7 | Basic CLAUDE.md exists but is thin — missing key sections like product description, tech stack, conventions, or project structure. Little evidence of maintenance over time. May describe workflow but not the product itself. |
| 8–10 | Solid CLAUDE.md covering product overview, business domain, tech stack, key commands, and conventions. Claude would understand both *what the product is* and *how to work on it*. Some evidence it was updated as the project evolved. |
| 11–13 | Comprehensive CLAUDE.md with clear structure. Covers product identity (what it is, who it's for, how it works), domain model, business rules, tech stack, conventions, folder structure, key commands, and development workflow. Evidence of iterative updates in git history. |
| 14–15 | Exceptional. CLAUDE.md is a genuine operating manual — well-maintained, detailed, and clearly evolved throughout the project. Contains rich business context (domain concepts, business rules, edge cases) so Claude can make informed product decisions, not just follow instructions. Additional context files (.claude/ configs, rules files, etc.) complement the main CLAUDE.md. Claude would have strong context from these files alone. |

**What to look for:**
- **Product context (critical):** Does the CLAUDE.md explain what the product is, who it's for, and what problem it solves? Are domain concepts defined (e.g., what is an "issue type", what are the workflow statuses, what does "assignee" mean in this context)? Are business rules documented (e.g., status transition rules, field validation, priority ordering)? A CLAUDE.md that only describes agent routing and workflow orchestration — but never tells Claude what the product actually *is* — has a critical gap. Claude needs to understand the business domain to make good product decisions, not just follow mechanical instructions.
- **Tech stack & architecture (critical):** Does the CLAUDE.md explicitly state the tech stack (languages, frameworks, database, key libraries)? Is there an architecture overview — either in the CLAUDE.md itself or in a referenced architecture doc — that explains how the system fits together (e.g., frontend/backend split, API patterns, data flow, key dependencies)? Claude needs to know what technologies it's working with and how the pieces connect. A CLAUDE.md that omits the stack or architecture forces Claude to infer it from code, which wastes tokens and leads to mistakes.
- Are there additional context files beyond the root CLAUDE.md?
- Has the CLAUDE.md been updated over time (check git log for the file)?
- Would Claude have enough context to understand the project from these files?
- **Quality check:** Is the content sharp and specific to this project, or generic boilerplate that could apply to any repo? Is it concise and well-organised, or bloated with unnecessary detail? Does it contain accurate, up-to-date information, or stale/wrong content? Would having this file genuinely make Claude more effective, or is it just noise?

---

### 2. Project Structure & Organisation (9 points)

| Score | Criteria |
|---|---|
| 0–2 | Flat or chaotic structure. Files dumped without organisation. |
| 3–5 | Basic structure but inconsistent. Some logical grouping but naming is unclear or directories are poorly organised. |
| 6–7 | Well-organised with clear separation of concerns. Logical directory structure, sensible naming conventions. |
| 8–9 | Excellent structure. Clean, intuitive, easy to navigate. Clear separation of frontend/backend/config/tests. Follows established conventions for the chosen framework. Evidence of deliberate architectural choices beyond default scaffolding. |

**What to look for:**
- Is there clear separation of concerns (frontend, backend, config, tests)?
- Are naming conventions consistent?
- Would a new developer (or Claude) quickly understand where things live?
- **Quality check:** Does the structure reflect genuine architectural thinking, or is it just the default scaffolding from a framework? Are there signs the participant deliberately organised things (e.g., grouping by feature vs by type), or did they just accept whatever Claude generated?

---

### 3. Config Maintenance & Evolution (4 points)

This criterion checks whether the participant treated their AI environment as a **living system** that evolves with the project, or as a one-time setup that was never revisited. Config files are not static — as the project grows, the CLAUDE.md, rules, hooks, and agents should be updated to reflect new patterns, new conventions, and lessons learned.

| Score | Criteria |
|---|---|
| 0–1 | Config files written once and never updated. No evidence of iteration. Setup appears to be a one-time dump. |
| 2 | Some updates to config files, but minimal. Maybe the CLAUDE.md was tweaked once or twice. Most config is static from initial setup. |
| 3 | Clear evidence of ongoing config maintenance. CLAUDE.md updated multiple times as features were added. Rules or hooks adjusted based on experience. Config reflects the current state of the project, not just the initial plan. |
| 4 | Config files actively maintained throughout the project. Git history shows regular updates to CLAUDE.md, rules, hooks, or agents as the project evolved. There's evidence of refinement — config was improved based on what worked and what didn't, not just expanded. The environment grew with the project. |

**What to look for:**
- Run `git log --oneline -- CLAUDE.md` — how many commits touch the CLAUDE.md? Are they spread across the project timeline or clustered at the start?
- Run `git log --oneline -- '.claude/**' '.clauderules' '**/.clauderules'` — were rules, hooks, agents, or skills updated after initial creation?
- Is the CLAUDE.md's "current state" section (if any) actually current, or stale?
- Were config files refined based on experience (e.g., "updated hook to also check X after discovering Y"), or just created once and left?
- **Quality check:** Updates that just add more content aren't necessarily better. Look for evidence of refinement — tightening rules, removing things that didn't work, updating conventions as the codebase matured. A CLAUDE.md that was edited 20 times but just grew longer each time is less impressive than one edited 10 times with clear improvements.

---

### 4. Planning Artifacts (8 points)

| Score | Criteria |
|---|---|
| 0–2 | No planning artifacts at all. Appears to have jumped straight into coding. |
| 3–4 | Minimal planning — maybe a basic README or a loose task list. No real evidence of upfront thinking. |
| 5–6 | Meaningful planning docs present. PRD, task breakdown, or architecture doc that shows thinking before coding. Content is specific to this project. |
| 7–8 | Strong planning discipline. PRD, architecture decisions, task breakdowns, and possibly a decision log. Plans are detailed enough to guide development, show genuine forethought, and reflect the codebase that was actually built. Git timestamps confirm planning preceded implementation. |

**What to look for:**
- Are there PRDs, architecture docs, task breakdowns?
- Do the plans show genuine thinking, or are they boilerplate?
- **Timing check (critical):** Were planning docs committed *before* code? Check git timestamps. Plans committed after the code they describe are retrospective documentation, not planning. This is a key differentiator.
- **Accuracy check:** Do the architecture docs and PRDs reflect the actual codebase that was built, or are they aspirational documents that drifted from reality? A planning doc that matches the implementation is evidence it was genuinely used to guide development.
- Are there decision logs or ADRs?
- **Quality check:** Read the actual content of planning docs. Are they specific to this project with real decisions and trade-offs, or are they generic templates filled in by AI? Do ADRs document real choices ("we chose X over Y because...") or just describe what was built?

---

### 5. Testing (13 points)

| Score | Criteria |
|---|---|
| 0–3 | No test framework set up. No tests. |
| 4–6 | Test framework is configured and test files exist, but **tests do not execute successfully** (missing dependencies, broken config, runtime errors). The intent is there but the execution is not. Alternatively: tests run but are trivial (few tests, no meaningful assertions). |
| 7–9 | Solid testing setup with meaningful tests across key functionality. Tests actually run and pass (verified by committed test output log). Tests cover real behaviour, not just smoke tests. |
| 10–13 | Comprehensive testing. Good coverage across the codebase, tests are well-organised, and there's evidence tests were written alongside features (not bolted on at the end). Test output log shows all tests passing. Tests verify business logic, edge cases, and error handling. |

**Hard gate:** If there is no committed test output log demonstrating that tests execute and pass, the maximum score for this criterion is **6/13**. Test code that looks good on paper but cannot be verified as running is capped. Participants should commit their test runner output (e.g., `test-results.log` or similar) to their repo.

**What to look for:**
- Is a test framework configured and working?
- **Is there a committed test output log?** This is the primary evidence that tests run and pass. Without it, we cannot verify claims.
- Is there meaningful coverage (not just one token test)?
- Were tests written incrementally (check git history) or dumped at the end?
- **Quality check:** Open the actual test files and read them. Are the tests verifying real behaviour (e.g., "creating an issue with missing title returns 400") or just checking that components render without crashing? Are there assertions that test business logic, edge cases, and error handling, or are they shallow smoke tests? A repo with 30 meaningful tests should outscore one with 150 trivial ones. Check for test anti-patterns: tests that mock everything, tests with no assertions, tests that just check truthiness.

---

### 6. Automated Quality Checks (6 points)

| Score | Criteria |
|---|---|
| 0–1 | No linting, no type checking, no automated quality tooling. |
| 2–3 | Some configuration present (e.g., a linter config file) but incomplete or not fully wired up. Tools exist but aren't integrated into the development workflow. |
| 4–6 | Well-configured automated quality checks. Linting rules, formatters, and/or type checking in place and actively integrated into the workflow (e.g., pre-commit hooks, npm scripts, auto-format on save). Evidence these tools are actually being used (not just config files sitting there). |

**What to look for:**
- Is there a linter configured (ESLint, Biome, Prettier, ruff, etc.)?
- Is type checking enabled (TypeScript strict mode, mypy, etc.)?
- Are these tools integrated into the workflow (hooks, scripts, auto-run on edit)?
- Are these tools actually being used (check git history for lint fixes, type fixes)?
- **Quality check:** Are the linting rules meaningful and customised, or just the default config? Is TypeScript strict mode actually on, or is it set to strict but littered with `any` types and `@ts-ignore` comments? The best setups integrate quality checks into the Claude Code workflow (e.g., a hook that runs the linter after every edit, or a pre-commit skill that gates on type-checking).

---

### 7. Claude Code Configuration & System Coherence (15 points)

This is the heart of the competition. This criterion evaluates not just what Claude Code features the participant configured, but whether those features form a **coherent, integrated system** that makes Claude genuinely more effective.

| Score | Criteria |
|---|---|
| 0–4 | No Claude Code configuration beyond the basics. Default setup only. Or: many config files exist but they are disconnected, generic, or show no understanding of why they were created. |
| 5–7 | Some meaningful configuration — rules files, a few custom commands, maybe a hook. Shows awareness of Claude Code's capabilities but the pieces don't form a connected system. Individual files may be good but they work in isolation. |
| 8–11 | Strong Claude Code configuration with evidence of system thinking. Rules, hooks, skills, and/or commands work together to create a real workflow. For example: CLAUDE.md defines the process → rules enforce conventions → hooks automate quality gates → skills handle common tasks. The participant clearly understands *why* they configured things this way. |
| 12–15 | Exceptional integrated system. Every piece of configuration reinforces the others. The CLAUDE.md, rules, hooks, skills, and commands form a coherent end-to-end workflow where Claude is guided from receiving a task through to delivering tested, quality-checked code. There's evidence of deliberate design decisions (e.g., choosing NOT to add something, or documenting why a particular approach was taken). The system is tight — no bloat, no redundancy, every piece earns its place. |

**What to look for:**
- Are there .claude/ configuration files?
- Custom rules files (path-scoped or global)?
- Skills, hooks, or slash commands defined?
- MCP server configurations?
- Does the configuration show genuine investment in the workflow?
- **Quality check:** Read the actual rules and agent definitions. Are they well-written with clear, specific instructions, or are they vague and generic? Do hooks fire at the right times and do something useful, or are they noisy/redundant? Having 10 agents is not better than having 3 if the 3 are well-designed and the 10 are bloated. Are MCP servers actually useful for this project, or were they added just to have them? Look for evidence the participant understands *why* they configured things this way — not just that they configured them.
- **System coherence (critical):** This is the key differentiator. Score the configuration as a *system*, not as individual files. Ask: if I traced a typical development task from start to finish, would these config files guide Claude through it smoothly? Does the CLAUDE.md tell Claude what process to follow? Do rules enforce that process? Do hooks catch mistakes automatically? Do skills automate repetitive steps? Do slash commands tie common flows together? A small number of well-connected config files that form a real pipeline should outscore a large number of disconnected files. The question is not "how much did they configure?" but "does their configuration work as a system?"

---

### Phase 1 Score Summary

| Criterion | Max Points |
|---|---|
| CLAUDE.md & Context Files | 15 |
| Project Structure & Organisation | 9 |
| Config Maintenance & Evolution | 4 |
| Planning Artifacts | 8 |
| Testing | 13 |
| Automated Quality Checks | 6 |
| Claude Code Configuration & System Coherence | 15 |
| **Total Phase 1** | **70** |

---

## Phase 2 — Feature Build (30 points)

Scored from the asciinema terminal recording, the `feature/saved-filters` branch diff, and (if cost tracking is enabled) the tracked API cost.

> **Note for organisers:** if Phase 2 cost tracking is disabled in `config.yml`, redistribute the 4 cost-to-build points across Workflow Efficiency (+2) and Environment Effectiveness (+2). Update this section accordingly during setup.

### 1. Workflow Efficiency (8 points)

| Score | Criteria |
|---|---|
| 0–2 | Chaotic approach. No clear plan, jumping between tasks, lots of wasted effort. |
| 3–4 | Some structure but inefficient. May have planned loosely but execution was scattered. |
| 5–6 | Clear plan-build-test flow. Read the spec, broke it down, built incrementally, verified along the way. |
| 7–8 | Excellent workflow. Smooth progression from spec to delivery. Clear planning phase, focused execution, systematic verification. Minimal wasted effort. |

**What to look for:**
- Did they read and analyse the spec before jumping in?
- Was there a visible planning step (task breakdown, architecture thinking)?
- Did they build incrementally or try to do everything at once?
- Was there a logical flow from start to finish?

---

### 2. Environment Effectiveness (8 points)

| Score | Criteria |
|---|---|
| 0–2 | Claude was constantly confused, needed repeated corrections, or didn't leverage the environment at all. Setup provided little benefit. |
| 3–4 | Environment helped somewhat but Claude still struggled with context, conventions, or project understanding in places. |
| 5–6 | Environment clearly helped Claude. It understood the project, followed conventions, and integrated the new feature cleanly. Few context-related issues. |
| 7–8 | Environment was a force multiplier. Claude had strong context from the CLAUDE.md and config, followed established patterns, and the participant's tooling (hooks, skills, rules) visibly streamlined the process. |

**What to look for:**
- Did Claude understand the project context without lengthy explanations?
- Did Claude follow the project's conventions and patterns?
- Did the participant's Claude Code config (hooks, skills, rules) visibly help?
- How many times did the participant need to correct or re-explain things?

---

### 3. Cost-to-Build (4 points)

| Score | Criteria |
|---|---|
| 0–1 | Very high API cost relative to what was delivered. Suggests an inefficient environment — lots of wasted tokens, re-prompting, or lack of context. |
| 2 | Moderate cost. Some inefficiency but reasonable for the scope of work. |
| 3 | Good cost efficiency. The environment appears to have reduced unnecessary token usage through good context and configuration. |
| 4 | Excellent cost efficiency. Low API spend relative to output, suggesting a well-configured environment that gives Claude strong context and minimises wasted effort. |

**How to score:** Rank all participants by API cost for Phase 2. The scoring should consider cost relative to what was achieved — the cheapest isn't automatically the best if they delivered less. The goal is to identify where good environment setup translated into efficient API usage.

---

### 4. Time-to-Build (4 points)

| Score | Criteria |
|---|---|
| 0–1 | Very slow relative to what was delivered. Extended periods of being stuck, excessive back-and-forth, or significant wasted time. |
| 2 | Moderate pace. Some delays but generally kept moving. |
| 3 | Good pace. Steady progression with minimal wasted time. Environment clearly helped maintain momentum. |
| 4 | Excellent speed. Fast, focused build with no significant delays. Environment was a clear force multiplier enabling rapid delivery. |

**How to score:** Measured from the asciinema terminal recording (start to finish). Rank all participants by wall-clock time. As with cost, consider time relative to what was achieved — fastest isn't automatically best if they delivered less. The goal is to identify where a well-configured environment translated into faster delivery.

---

### 5. Error Recovery & Debugging (3 points)

| Score | Criteria |
|---|---|
| 0 | Got stuck on errors with no clear recovery strategy. Manual debugging with little help from the environment. |
| 1 | Recovered from errors but slowly. Some use of tests or logs but not systematic. |
| 2 | Good error handling. Used tests, linting, or other tools to identify and fix issues. Recovered without major time loss. |
| 3 | Excellent debugging workflow. Tests caught issues early, error messages were clear, and the participant used their tooling effectively to diagnose and fix problems quickly. |

**What to look for:**
- When errors occurred, how did they diagnose and fix them?
- Did tests help catch issues early?
- Did linting or type checking prevent errors?
- How much time was lost to debugging vs productive building?

---

### 6. Testing Discipline (3 points)

| Score | Criteria |
|---|---|
| 0 | No tests written for the new feature. No evidence of verification. |
| 1 | Minimal testing. Maybe ran existing tests but didn't write new ones for the feature. |
| 2 | Wrote tests for the new feature. Tests run and pass at the end of the session. |
| 3 | Strong testing discipline. Tests written alongside the feature (not just at the end). Existing tests still pass. Clear evidence of test-driven or test-supported development. |

**What to look for:**
- Did they write tests for the new feature?
- Were tests written alongside development or bolted on at the end?
- Do all tests (existing + new) pass at the end?
- Did tests help catch issues during development?

---

### Phase 2 Score Summary

| Criterion | Max Points |
|---|---|
| Workflow Efficiency | 8 |
| Environment Effectiveness | 8 |
| Cost-to-Build | 4 |
| Time-to-Build | 4 |
| Error Recovery & Debugging | 3 |
| Testing Discipline | 3 |
| **Total Phase 2** | **30** |

---

## Final Score

| Phase | Max Points |
|---|---|
| Phase 1 — Environment Audit | 70 |
| Phase 2 — Feature Build | 30 |
| **Grand Total** | **100** |

---

## Scoring Notes

- All scoring is done by Claude using this rubric. Scores must be justified with specific evidence from the repo (Phase 1) or terminal recording (Phase 2).
- Each criterion must include a brief written justification explaining the score, citing specific examples.
- Scores should be calibrated across all participants — score everyone, then review for consistency before finalising.
- Where a criterion is ambiguous or evidence is unclear, err on the side of the participant (benefit of the doubt).
- Cost-to-build and time-to-build scoring is relative — participants are ranked against each other, not against an absolute benchmark.
