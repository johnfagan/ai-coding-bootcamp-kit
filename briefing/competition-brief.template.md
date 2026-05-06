# {{PROGRAM_NAME}}

## Why Are We Doing This?

We're kickstarting our transition from traditional developers to **AI-native developers**. We've all been using AI to varying degrees, but there's a massive difference between basic prompting and having a properly optimised environment and workflow for AI-assisted development.

This competition is designed to accelerate that shift. By the end, you'll have hands-on experience setting up and maintaining an AI-native development environment — a skill set that's increasingly essential. You're evolving from hands-on doers into software architects, product thinkers, and technical managers. Think of it as becoming a T-shaped developer: deep expertise in your core area, plus broad capability across the new AI-native landscape.

---

## The Competition at a Glance

| Detail | Info |
|---|---|
| **What you're building** | JIRA-lite — a lightweight issue management system |
| **What we're actually evaluating** | Your AI-native development environment, setup, and workflows |
| **Tool** | Claude Code in terminal only (no IDE, no VS Code) |
| **Tech stack** | {{TECH_STACK_CONSTRAINT}} |
| **Run locally or deploy?** | Up to you — local is fine |
| **Timeline** | {{START_DATE}} – {{PHASE1_DEADLINE}} |
| **Prizes** | {{PRIZE_BLURB}} |
| **Ranking** | {{RANKING_STYLE_BLURB}} |
| **Judged by** | AI (Claude), using a structured rubric |

**Important:** The product you build is just the vehicle. We need to see it working, but the real assessment is how well you've set up your environment and how effectively you use it to build software with AI.

---

## Rules

1. **Claude Code in terminal only.** No IDE, no Visual Studio Code, no other editor. You work in the terminal.
2. **Tech stack:** {{TECH_STACK_CONSTRAINT}}.
3. **Auth is de-scoped.** Don't worry about authentication or authorisation — it's not part of the evaluation.
4. **Work individually.** This is a solo competition.
5. **You can run locally.** Deployment is optional and not required.

---

## Recommended Approach

Before you start building, consider spending the first 2–3 days doing Anthropic's training courses on Claude Code and AI-native development. You'll likely move faster in the second half of the week if you invest in learning the tooling first. It might feel counterintuitive, but jumping straight into building without understanding how to properly configure your environment could cost you time (and points).

Key areas to focus on when setting up your environment:

- **CLAUDE.md and context files** — These are your state machine. Keep them up to date as you learn and build. They should describe your project, conventions, and how things work together.
- **Project structure** — Organised, logical, and easy for both humans and AI to navigate.
- **Git workflow** — Commit frequently with clear, meaningful messages. Show an incremental approach.
- **Testing** — Set up a testing framework and write tests as you go. Commit a test output log so we can verify your tests run.
- **Planning artifacts** — PRDs, task breakdowns, architecture docs, ADRs. Show your thinking — and commit plans *before* the code they describe.
- **Claude Code configuration** — Rules files, skills, hooks, agents, MCPs, slash commands. The pieces should form a coherent system, not a pile of disconnected files.

---

## What You're Building: JIRA-lite

Everyone's used JIRA. We're all building a lightweight version of it. Here's what's expected at a minimum:

### Must-Have Features

- **Issue types** — Configurable (e.g., Epic, User Story, Task, Bug)
- **Issue fields** — Title, description, status, priority, assignee
- **Workflows/statuses** — Configurable or hardcoded (e.g., Planning → Ready to Start → In Progress → Done)
- **List view** — With filtering and sorting
- **Kanban board view** — Visual board of issues by status
- **Assign issues** — Ability to assign issues to people

### Nice-to-Have (Not Required)

- Comments on issues
- Attachments
- Deployment to a hosted environment

---

## How You'll Be Judged

There are two phases of judging. **Phase 1 carries the majority of the score.**

### Phase 1 — Environment Audit (70 points)

When time is called, an audit pipeline will run against your project repository. AI judges will evaluate:

- Quality and completeness of your CLAUDE.md and context files
- Project structure and organisation
- Config maintenance & evolution (did your environment grow with the project?)
- Planning artifacts (PRDs, task breakdowns, architecture docs, ADRs)
- Testing setup, coverage, and a committed test output log
- Automated quality checks (linting, type checking, formatters)
- Claude Code configuration and how coherently it works as a system

**This is the bulk of your score.** Invest your time here. The judging is force-ranked across all participants, criterion-by-criterion — so directly compare yourself to your colleagues, not to an absolute bar.

### Phase 2 — Surprise Feature (30 points)

On **{{PHASE1_DEADLINE}} morning**, we'll drop a surprise feature spec. You won't know what it is in advance.

Here's how it works:

1. We share the feature spec.
2. You start a terminal recording using **asciinema** (setup instructions will be shared with the spec).
3. You create a feature branch with the exact name we tell you.
4. You use the **fresh API key** we issue (so we can track cost-to-build).
5. You build the feature on the branch using your existing setup. Take as long as you need — but the deadline is **{{PHASE2_DEADLINE}} {{TIMEZONE}}**.
6. You stop the recording, commit it to your repo, and push the branch.

Phase 2 evaluates: workflow efficiency (8), environment effectiveness (8), cost-to-build (4), time-to-build (4), error recovery (3), testing discipline (3).

This phase tests whether your setup actually works in practice — not just whether it looks good on paper.

### Show & Tell

After results are out, we'll get together for a Show & Tell. Each person gets ~15 minutes to demo their product, sneak peek their setup, share one thing they're proud of, and one thing they learned.

---

## Timeline

| Date | What |
|---|---|
| **{{START_DATE}}** | Competition starts — begin setup and building. Recommended: spend 2–3 days on Anthropic training first. |
| **{{TIP_DATE}}** | Mid-week tip — you'll receive one personalised hint about your biggest improvement area. |
| **{{PHASE1_DEADLINE}} morning** | Phase 1 deadline (audit runs) + Phase 2 surprise feature spec drops + fresh API keys issued. |
| **{{PHASE2_DEADLINE}} {{TIMEZONE}}** | Phase 2 deadline. Asciinema recording + feature branch must be pushed. |
| **After deadline** | Judging runs. Results published shortly after. |

---

## Getting Started

1. **Set up Claude Code** in your terminal if you haven't already
2. **Do some training** — Anthropic's courses are a good starting point
3. **Create your project repo**, invite the organiser, and start configuring your environment
4. **Start with your CLAUDE.md** — this is the foundation of your AI-native setup. Cover what your product *is*, not just how to work on it.
5. **Build incrementally** — commit often, plan before you code, keep your context files updated
6. **Don't forget testing** — and commit a test output log

---

## Questions?

Reach out on {{COMMS_CHANNEL}} if anything's unclear. {{ORGANISER_NAME}} will answer.

Good luck — and remember, it's about the journey (your setup and workflow), not just the destination (the product).
