# JIRA-lite — Product Specification

You're building a lightweight clone of JIRA. The product itself isn't being judged on polish — it's the vehicle for judging your AI-native development environment. But it does need to actually work and meet the must-haves below.

---

## Must-Have Features

### Issue Types
Configurable issue types (e.g., Epic, User Story, Task, Bug). Hardcoded is fine if you'd rather not build configuration UI — but the underlying model should support multiple types.

### Issue Fields
Each issue should have at minimum:
- **Title** (required, short string)
- **Description** (optional, longer text)
- **Status** (one of the configured workflow statuses)
- **Priority** (e.g., Low / Medium / High / Critical — your choice of values)
- **Assignee** (a person — see "People" below)

### Workflow / Statuses
A set of statuses that an issue moves through, e.g.:

```
Planning → Ready to Start → In Progress → Done
```

You can hardcode the statuses or make them configurable. The transitions can be permissive (any status to any status) — workflow rules aren't part of the must-haves.

### People
A way to model the humans who can be assigned to issues. A simple `users` table or an in-memory seed list is fine. **Auth is explicitly de-scoped** — don't build login flows, sessions, or permissions.

### List View
A view that displays all issues in a list/table. Must support:
- **Filtering** by at least: status, priority, assignee, issue type
- **Sorting** by at least: created date and priority

### Kanban Board View
A view that displays issues grouped into columns by status. Drag-and-drop is nice but not required — clicking to change status is fine.

### Assigning Issues
Ability to set an assignee on an issue (in create flow, edit flow, or both).

---

## Nice-to-Have (Not Required)

These won't be judged but are reasonable extensions if you have time:

- **Comments** on issues
- **Attachments** (file uploads)
- **Deployment** to a hosted environment
- **Search** across issue titles and descriptions
- **Labels / tags** on issues
- **Activity log** showing changes to an issue

---

## Out of Scope

Don't waste time on:

- **Authentication / authorisation** — explicitly de-scoped
- **Multi-tenancy** — assume one organisation
- **Email notifications**
- **Mobile apps** — desktop web is fine
- **Permissions** — anyone can do anything
- **Reports / dashboards / analytics**

---

## Tech Stack

Use whatever you're comfortable with — this is your environment, your call. Common reasonable picks:

- **Frontend:** React, Vue, Svelte, or HTMX. Plain HTML + JS is also fine.
- **Backend:** Node/Express, Python/FastAPI, Python/Django, Go, Rails, etc.
- **Database:** Postgres, SQLite, MySQL, MongoDB. SQLite is great for a one-week build.
- **Hosting:** Local is fine. Vercel, Fly.io, Railway, or your usual platform if you want to deploy.

The product doesn't need to look pretty. It needs to work and meet the must-haves.

---

## What Judging Will Actually Look At

The product is checked for "does it run and do the must-haves work?" Beyond that, the judging focuses on **how you built it**, not the product itself:

- Does your CLAUDE.md tell Claude what this product is and how to work on it?
- Are there planning docs? Were they written before the code?
- Are there meaningful tests with a committed test output log?
- Is your Claude Code configuration coherent and useful?
- Is your git history clean and incremental, or one big dump at the end?

See `judging/rubric.md` for the full scoring criteria.
