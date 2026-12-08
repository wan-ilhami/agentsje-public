# Versions

| Package  | Version | Updated |
|----------|---------|---------|
| frontend | 0.1.0   | 2026-12-08 |
| backend  | 0.1.0   | 2026-12-08 |

Runs locally only. There is no hosted deployment.

## Changes

### 2026-12-08
- Per-agent daily and monthly token caps, checked before each model call, with spend against cap in Usage.
- Inline comments on diff lines of a coding task; they feed the follow-up run as review notes.
- Live token meter for a running task, exact totals when it finishes.
- The thread view is an accessible modal dialog (focus trap, focus return).
- The egress proxy for coding containers starts with the first coding task and stops with the backend.

### 2026-12-04 to 2026-12-05
- Edit and retry a failed task; pause a schedule or run it now; cancel everything open; delete finished tasks older than N days.
- Webhooks are signed and retried; export and import now include templates and webhooks.
- Health view shows database, sandbox and egress proxy status; clearer error text, no double submits.
- Allow-list for who may sign in; read-only viewer access for other users.
- `/metrics` endpoint with request counts and latency; accessibility contrast and ARIA fixes.

### 2026-12-03
- Line notes on a gated plan produce a revised plan.

### 2026-11-24 to 2026-11-28
- Coding mode runs in a Docker container with the subscription login; no API keys, no unsandboxed fallback.
- Container egress limited to the engine API hosts through an allowlist proxy.
- Sign-in through single sign-on, with a no-login local mode; back-channel logout.
- Morning brief of your repos, cost estimate before a run, ready-made chore templates.
- Request ids, JSON logs and an origin check on writes.

### 2026-11-21 to 2026-11-23
- First-run help, Ctrl/Cmd+K quick jump, optional Langfuse run tracing, weekly eval gate.

### 2026-11-14 to 2026-11-15
- First release: the 3D office, Chief of Staff delegation, coding tasks with a review gate, plan approval, schedules,
  templates and chains, notes, per-agent memory, usage and budget, design system, end-to-end tests. Renamed to agentsje.
