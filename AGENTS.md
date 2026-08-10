# Shared project memory

## Before starting work

- Read `memory/MEMORY.md`.
- Identify the relevant project under `memory/PROJECTS/`.
- Read that project's `HANDOFF.md` first. Read `DECISIONS.md` and
  `PROJECT_CONTEXT.md` when their context is relevant.
- Treat memory as a fast-start guide, not proof. Verify claims in source, Git
  history, tests, logs, or the live system before relying on them.

## While working

- Keep work within the user's requested scope. Ask before changing production
  data, deployment state, authentication, billing, permissions, or external
  communications.
- Do not store credentials, tokens, personal data, private links, or raw
  production logs here. Treat this repository as shareable by default.
- Explain important tradeoffs and append durable decisions to `DECISIONS.md`.

## Before ending a substantive session

- Replace the project's `HANDOFF.md` with the current focus, completed work,
  blockers, exact next action, files changed, and verification status.
- Append material reasoning to `DECISIONS.md`. Do not rewrite its history.
- Keep `MEMORY.md` concise. Add or update a pointer only when it helps a
  future person or agent find durable context.
