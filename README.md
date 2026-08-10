<img src="assets/agent-memory-system-banner.png" alt="Connected memory documents flowing through a versioned knowledge graph" width="100%">

# Agent Memory System Template

A privacy-first, Git-native template for giving coding agents durable shared context.

It helps separate AI sessions and tools pick up work without re-explaining the
project every time. The system is deliberately simple: Markdown and JSON files
that are auditable in Git and readable by people and agents alike.

This is a template, not an autonomous agent runtime. It does not call model
APIs, access your accounts, or deploy software.

## Why I built this

I work with more than one AI coding agent, often across separate sessions.
That is useful for implementation and review, but it creates a continuity
problem: important context ends up scattered across chat histories, each new
session has to rediscover decisions, and handoffs become vague summaries rather
than a reliable record of what happened and what should happen next.

I wanted something simpler and more durable than another SaaS layer. Git was
already the source of truth for my work, so I built a lightweight memory layer
beside it: plain files, readable without a special app, reviewable in a diff,
and useful to whichever agent or person joins the work next.

This public template contains only fictional examples. The real value is the
operating pattern: keep current state concise, preserve reasoning separately,
and make handoffs concrete enough that a fresh session can continue safely.

## What it solves

An agent may understand a project well during one session and lose that context
in the next. A second agent has the same problem. This repository provides a
small shared operating memory:

- `MEMORY.md` is a short index of durable context.
- `PROJECTS/<project>/HANDOFF.md` captures the exact next action.
- `DECISIONS.md` records why important choices were made.
- `PROJECT_CONTEXT.md` holds stable background.
- `templates/` keeps updates consistent.

## Start here

1. Click **Use this template**, then set **your copy** to **Private** before
   adding any real project context. This public repository is a sanitized
   example only. Your working memory will eventually contain project strategy,
   handoffs, and operational context, so it should not be public by default.
   If you clone instead, create a new private remote before you push it.
2. Replace the fictional `atlas` example under `memory/PROJECTS/` with your
   project.
3. Add the following operating contract to your agent guidance file. For
   Codex, this can be `AGENTS.md`; adapt it to the equivalent file for other
   tools.

   ```text
   # Shared project memory

   Before starting work:
   - Read memory/MEMORY.md.
   - Identify the relevant project under memory/PROJECTS/.
   - Read that project's HANDOFF.md first, then DECISIONS.md and
     PROJECT_CONTEXT.md when their context is relevant.
   - Treat memory as a fast-start guide, not proof. Verify claims in source,
     Git history, tests, logs, or the live system before relying on them.

   While working:
   - Keep the task within the requested scope. Ask before taking an action
     that changes production data, deployment state, authentication, billing,
     permissions, or external communications.
   - Do not put secrets, credentials, personal data, private URLs, or raw
     production logs in this repository.
   - Explain important tradeoffs and record durable decisions in DECISIONS.md.

   Before ending a substantive session:
   - Replace HANDOFF.md with the current focus, completed work, blockers,
     exact next action, files changed, and verification status.
   - Append material reasoning to DECISIONS.md. Do not rewrite its history.
   - Keep MEMORY.md concise. Add or update a pointer only when it helps a
     future person or agent find durable context.
   ```

4. Explicitly ask the agent to save its memory at the end of each substantive
   session. Agent guidance tells it *how* to update memory, but your prompt
   makes the update part of the task. Paste this before you wrap up:

   ```text
   Before you finish, save the durable memory from this session.

   Update the relevant project's HANDOFF.md with current state, completed
   work, blockers, the exact next action, files changed, and verification
   status. Append any durable reasoning or decisions to DECISIONS.md. Update
   MEMORY.md only if a future person or agent needs a new pointer. Keep private
   data and secrets out of the memory. Show me the diff when you are done.
   ```

   For an already established workflow, a short version is enough:

   ```text
   Save the memory before we wrap up. Update the handoff and any durable decisions.
   ```

5. Review the memory diff, then commit the approved changes with a descriptive
   message. Do not assume an agent will save memory automatically.

## Privacy model

**Make your working copy a private repository.** This public repository is a
template, not a recommended home for real memory. Privacy does not remove the
need for care, though: treat every memory entry as potentially shareable and do
not place secrets, credentials, customer data, private URLs, production logs,
or sensitive personal information in it. Use references to approved secure
systems instead of copying sensitive values.

The included `scripts/secret-scan` is a lightweight safety net, not a promise
that every secret will be caught. Enable repository secret scanning and use a
dedicated tool such as Gitleaks before any automatic sync or public release.

## Layout

```text
memory/
  MEMORY.md                    # compact index
  PROJECTS/<project>/
    HANDOFF.md                 # current state and exact next action
    DECISIONS.md               # append-only decision history
    PROJECT_CONTEXT.md         # durable background
templates/                     # copyable starting points
scripts/                       # optional validation and run creation helpers
docs/PRIVACY_CHECKLIST.md      # review before publishing or sharing
```

## Working convention

`HANDOFF.md` is current state, so replace it when the work materially changes.
`DECISIONS.md` is history, so append to it. Keep the index brief. It should
link to details, not duplicate them.

The sample project is entirely fictional and safe to delete.

## Validate

```bash
scripts/validate-memory
```

The script confirms the expected structure, checks for merge markers, and runs
the lightweight scanner. It does not send data anywhere.

## License

[MIT](LICENSE)
