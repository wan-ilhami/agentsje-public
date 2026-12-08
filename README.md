# agentsje

**An AI company you can walk through.**

agentsje is a game-style web app for one owner. You are the CEO of an open-plan office staffed by AI agents. You walk the
floor in a 3D office, brief one agent, the Chief of Staff, and she plans the work, delegates it across departments and
writes one final answer back to you. Every agent is a real coding agent run headless on your own machine.

Who it is for: a single person who wants a team of specialised agents, with a review step before anything touches a repo.

## Screenshots

![The office floor: Executive, Paid Media and Sales zones, the CEO avatar and the team roster](./assets/screenshots/office.png)

The CEO stands on the Executive floor. Each department has a zone of desks, the panel on the right lists the team, and
the bar at the bottom briefs the Chief of Staff.

![Board with a working task and finished delegated tasks, with token counts](./assets/screenshots/board.png)

The board follows every task: queued, working, waiting on the team, awaiting approval, done or failed.

![Templates: saved tasks with an argument placeholder](./assets/screenshots/templates.png)
![Schedules: a recurring weekly task with run now and pause](./assets/screenshots/schedules.png)
![Usage: tokens and run time per agent, with a daily budget](./assets/screenshots/usage.png)
![Settings: health, export and import, history cleanup, webhooks](./assets/screenshots/settings.png)
![Company notes shared with every agent](./assets/screenshots/notes.png)

## Features

### The office
- Three.js isometric floor with one desk per agent and a zone per department.
- Walk with the keyboard (WASD) or click to walk with pathfinding; click an agent to talk to them.
- Live status above each head, delegates walking to the delegator's desk, paper flows between desks.
- Day and night lighting (auto, day, night, manual), minimap, adaptive quality, touch joystick.
- Team roster with search, favourites and department groups; first-run coach; Ctrl/Cmd+K quick jump.

### The company
- 615 agents in 23 departments, each a Markdown file with a role and up to five skills; 495 vendored skills.
- Department leads delegate inside their department; the Chief of Staff delegates company-wide.
- Per-department coding and writing rules injected into prompts, reloaded without a restart.
- Ready-made task commands (feature, review, build-fix, plan, PRD, per-language build, test and review) and chore templates.

### Delegation
- Briefing bar with agent, optional repo, template and chain steps.
- The Chief splits a brief across leads and specialists; children run in parallel; the parent writes the combined answer.
- Depth, fan-out and total token ceilings per task tree.
- Follow-up tasks carry the thread's earlier prompt, result and changed files.
- Cost estimate before a run.

### Coding tasks and review
- A task pointed at a git repository runs in its own worktree inside a locked-down container.
- Plan-first gate: plan, approve, reject or revise with per-line notes, then code.
- Diff review with apply or discard, inline diff-line comments that feed a follow-up run, downloadable output files.
- Live output and a live token meter while a task runs, exact totals when it ends.
- Retry a failed task, edit and retry, cancel one task or everything open.

### Board and history
- Board, Threads and History views; filters by status, agent and "mine/coding"; full-text task search.
- Global search across tasks, notes and output files.
- Export a thread; desktop and sound notifications; toasts.

### Automation
- Templates with an argument placeholder, run on demand.
- Multi-step chains where each step receives the previous output.
- Schedules (hourly, daily, weekly, custom) with pause and run now; optional plan gate for coding schedules.
- Webhooks to Slack, Discord or any URL for done, failed, approval and review events; signed and retried.
- Per-agent memory notes, searchable, written after tasks when enabled.
- Company notes given to every agent as context.
- Morning brief of your local repos: status, dependencies, recent activity.

### Budget and usage
- Usage by agent, department or day with a date range; tokens in and out, run time, counts.
- Daily token and run-time budget that also stops delegation.
- Per-agent daily and monthly token caps.
- Optional run tracing to Langfuse; prompt evals runnable as a weekly gate.

### Safety and access
- Plan mode sandboxed; coding mode only in a container with an egress allowlist proxy; no API keys, subscription logins only.
- Untrusted-data tagging for notes, memory and earlier results; strict delegation parsing.
- Token auth with admin and read-only viewer roles, rate limiting, origin checks, request ids and JSON logs.
- Optional single sign-on with an email allow-list; local no-login mode otherwise.
- Health and readiness views (database, sandbox, proxy), JSON export and import, retention cleanup, metrics endpoint.

## Tech stack

Next.js 16, React 19, Three.js, TanStack Query; Bun backend in TypeScript with a ports-and-adapters layout; Postgres;
Docker for the coding sandbox; Playwright end-to-end tests with an accessibility scan; promptfoo evals.

## How it is built

The browser talks to a Next.js server, which proxies to a Bun API and adds the credential. The API runs a task engine over
Postgres and starts one agent CLI process, or one throwaway container, per run. See [`ARCHITECTURE.md`](./ARCHITECTURE.md)
and [`VERSIONS.md`](./VERSIONS.md).

## What this repository is

The public showcase of agentsje. The application code lives in a private repository. This repo holds only the product
description, architecture overview, version notes and screenshots: no source code, keys, tokens, internal URLs or personal data.
