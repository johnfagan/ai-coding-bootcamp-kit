# Phase 2 — Surprise Feature Spec

> **Organiser:** keep this file private until Phase 2 spec-drop day. Do NOT share it with participants before then.

## Feature: Saved Filters

Add **Saved Filters** to your application so users can save, name, and quickly switch between their favourite filter combinations.

---

## Requirements

### Saving a Filter
- When a user has applied filters (e.g. status, priority, assignee) on the issue list or board view, they should be able to **save the current filter combination** as a named filter
- A "Save Filter" button or action should be accessible from the filtered view
- The user provides a **name** for the filter (e.g. "My Open Bugs", "High Priority In Progress")
- The saved filter must persist across page reloads (stored in the database, not just localStorage)

### Applying a Saved Filter
- Saved filters should be accessible from the issue list or board view — e.g. a dropdown, sidebar, or tab bar
- Clicking a saved filter **applies all its stored filter criteria** to the current view
- The user should be able to tell which saved filter is currently active (if any)

### Managing Saved Filters
- Users can **delete** a saved filter they no longer need
- Users can **rename** an existing saved filter

### What Gets Stored
Each saved filter must record at minimum:
- **Name** — user-provided label
- **Filter criteria** — the combination of filters (e.g. `status: "In Progress"`, `priority: "High"`, `assignee: "Alex"`)
- Any active **sort order** should also be saved if your app supports sorting

---

## What This Tests

This feature is designed to test your **development environment**, not your product knowledge. Specifically:

- **Data modelling** — can your environment help you add a new entity that stores structured filter criteria?
- **Cross-cutting changes** — saved filters touch the data model, API, and integrate deeply into existing list/board views. Does your setup handle that?
- **Migration handling** — you're adding a new table/collection to an existing database
- **Integration with existing UI** — hooking into your existing filter and view components without breaking them
- **JSON/structured data** — filter criteria need to be stored as structured data (e.g. JSON column) — tests how well your environment handles non-trivial schema choices
- **Testing** — do you write tests for the new feature?

---

## How It Will Be Judged (30 points total)

Your Phase 2 submission is evaluated on **how you build**, not just **what you build**. Three inputs are used:

1. **Terminal recording** (asciinema) — your workflow, how you interact with Claude Code, how you recover from errors
2. **Feature branch diff** (`feature/saved-filters` vs main) — the code you produce, tests you write, structural quality
3. **API cost** — from your fresh API key, reflecting how efficiently your environment uses tokens (if cost tracking is enabled for your competition)

### Scoring Criteria

| Criterion | Points | What We're Looking For |
|---|---|---|
| **Workflow efficiency** | 8 | Effective use of Claude Code. Clear prompting. Iterative approach. Not fighting the tool. |
| **Environment effectiveness** | 8 | Does your existing setup (CLAUDE.md, rules, hooks, skills) actually help you build faster? Does Claude know what patterns to follow? Do quality gates catch issues? |
| **Cost-to-build** | 4 | API token cost from your fresh key. Lower cost = better environment efficiency. |
| **Time-to-build** | 4 | Wall-clock time from recording start to finish. Measured from your asciinema recording. |
| **Error recovery & debugging** | 3 | How you handle things going wrong. Do you debug systematically or flail? |
| **Testing discipline** | 3 | Do you write tests for the new feature? Do existing tests still pass? |

---

## Submission Instructions

1. **Create a feature branch** called `feature/saved-filters` from your current main/master before starting
2. **Use the fresh API key** provided by the organiser (so cost-to-build can be tracked, if enabled)
3. **Start your asciinema recording** before you begin any work
4. Build the feature, committing to the `feature/saved-filters` branch as you go
5. **Stop the recording** when you're done
6. Commit the asciinema recording file to your repo
7. **Push the branch** to your remote
8. Let the organiser know you're done
9. **Deadline:** as communicated by the organiser

### Important Notes
- You may do **dry runs** before using your tracked API key — this is a learning experience
- You choose **when** to start — whenever you feel your environment is ready
- The branch name **must** be `feature/saved-filters` — this is how the organiser will find your diff
- Your terminal recording is your evidence of process — make sure it captures the full build
