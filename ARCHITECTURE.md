# Architecture

```mermaid
flowchart LR
  B[Browser: Next.js + Three.js office] -->|/api, live stream| P[Next server proxy]
  P -->|bearer token| H[Backend: Bun HTTP API]
  H --> O[Task engine]
  O --> D[(Postgres: task tree, notes, schedules, memory)]
  O -->|plan mode| A[Coding-agent CLI, sandboxed]
  O -->|coding mode| C[Throwaway Docker container]
  C -->|internal network| X[Egress allowlist proxy]
  X -->|HTTPS, allowlisted hosts| E[Engine APIs]
  O -.-> W[Slack / Discord / webhooks]
  P -.->|optional| S[Single sign-on]
```

The browser only talks to the Next.js server. Its proxy adds the API token and forwards to the backend, so the browser
never holds a credential. Everything runs on one machine.

## Backend: ports and adapters

- **domain**: pure logic (agents, prompts, delegation and hand-over parsing, schedules, usage and budget maths, auth checks).
- **app**: the task engine. One task per agent at a time, FIFO queue, parallel delegation, parent resumes to synthesise.
- **infra**: the only code touching Postgres, the agent CLI, Docker, git worktrees, the filesystem and server-sent events.
- **http**: routing, bearer auth with admin and viewer roles, rate limiting, request logging, metrics.

## Task lifecycle

`queued → working → (waiting → synth → working →) done | failed`

A gated coding task first runs in plan mode and waits in `approval`; approving reruns it in code mode with the plan
attached, rejecting or revising (with line notes) fails it or queues a new plan pass. Runs have a timeout and can be cancelled.

## Safety rails

- Plan mode runs sandboxed with a minimal environment; coding mode runs only inside a locked-down container
  (non-root, no capabilities, read-only root, memory and process limits). No container engine means no coding task.
- The container reaches the internet only through an allowlist proxy; everything else is refused.
- Task repositories must sit inside allow-listed roots; delegation depth, fan-out, chain length and token budgets are capped.
- User-supplied text in prompts is marked untrusted; delegation lines are read only from the model's own final reply.
- Webhooks go to https (or localhost) only; private ranges are refused and the resolved address is pinned.

## Frontend

A Next.js client with a Three.js office scene, a board with review and diff comments, and management views. State comes
from the REST API, TanStack Query for reads and a server-sent event stream that resyncs after reconnects. Pure logic is
in plain modules with unit tests; end-to-end specs drive the office in a real browser.
