# AI PM Portfolio Playground

A personal playground for practicing end-to-end product management — built and run with [Claude Code](https://claude.com/claude-code) and the **PM-OS** plugin, a set of skills that turn Claude into a PM workflow assistant (PRDs, roadmaps, launch plans, decisions, stakeholder updates, and more).

## What this is

This repo is my sandbox for practicing real PM workflows end-to-end and producing portfolio-ready artifacts I can show in job applications and interviews. Everything here is generated and iterated on through conversations with Claude Code, then committed to this repo like a normal engineering project — commits, a `main` branch, and a standard GitHub workflow (clone, edit, `git add` / `git commit` / `git push`).

The current focus product is an **AI Meeting Notes Summarizer for PMs** — see the PRD:
👉 [`knowledge/specs/prd-ai-meeting-notes-summarizer.md`](knowledge/specs/prd-ai-meeting-notes-summarizer.md)

## The PM workflow

Everything in `knowledge/` follows a consistent flow, mirroring how a real PM would move from context to shipped artifact:

```
context → OKRs → PRD → refine spec → roadmap → launch plan → case study
```

1. **Context** (`knowledge/pm-context.md`) — product, team, tools, and preferences, set up once via `/pm-setup`.
2. **OKRs** (`knowledge/okrs.md`) — what this product is trying to achieve this cycle.
3. **PRD** (`knowledge/specs/`) — a specific feature spec'd out via `/write-prd`, with user stories and Gherkin acceptance criteria.
4. **Refine spec** — the PRD gets stress-tested for gaps and ambiguity via `/refine-spec` before it's treated as final.
5. **Roadmap** (`knowledge/roadmap/`) — a Now / Next / Later plan built from the PRD via `/roadmap-builder`.
6. **Launch plan** (`knowledge/launches/`) — release checklist, rollout phases, and monitoring via `/launch-plan`.
7. **Case study** — the end result: a packaged narrative of the whole process, portfolio-ready.

## Repo structure

- `knowledge/pm-context.md` — product, team, and tooling context
- `knowledge/okrs.md` — current objectives and key results
- `knowledge/team.md` / `knowledge/team-workflow.md` — team structure and how this would run with real collaborators
- `knowledge/specs/` — PRDs
- `knowledge/decisions/` — decision log
- `knowledge/roadmap/` — roadmap
- `knowledge/launches/`, `knowledge/updates/`, `knowledge/metrics/`, etc. — filled in as the workflow progresses

## How to use this

If you have Claude Code with the PM-OS plugin installed, run `/pm-dashboard` from this repo for a status overview, or describe what you need in plain language (e.g. "write a PRD for X") and it'll route to the right skill.
