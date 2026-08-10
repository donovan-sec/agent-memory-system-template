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

1. Click **Use this template** or clone this repository into a private Git
   repository.
2. Replace the fictional `atlas` example under `memory/PROJECTS/` with your
   project.
3. Add this instruction to your agent guidance file:

   ```text
   Read memory/MEMORY.md at the start of every session. For work on a project,
   read memory/PROJECTS/<project>/HANDOFF.md before changing anything.
   ```

4. Update the handoff at the end of each substantive session.
5. Commit memory changes with descriptive messages.

## Privacy model

Treat this directory as if it could become public. Do not place secrets,
credentials, customer data, private URLs, production logs, or sensitive
personal information in it. Use references to approved secure systems instead
of copying sensitive values.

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
