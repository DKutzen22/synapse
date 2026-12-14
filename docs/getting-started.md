---
title: Getting Started
description: Step-by-step guide to installing Synapse, initializing state in a repository, and running /resume and /handoff in practice.
---

Synapse standardizes on **APM (Agent Package Manager)** for installation and **`.synapse/`** for project-local mutable state.

## Option 1: Install via APM (Recommended)

Add Synapse to your project's `apm.yml`:

```yaml
name: my-project
version: 1.0.0
targets:
  - antigravity
  - agent-skills
  - claude
  - cursor
  - copilot
  - gemini

dependencies:
  apm:
    - git: https://github.com/synapse-framework/synapse
      ref: v2.0.0
```

Then run:

```bash
apm install
```

APM places the immutable package cache in `apm_modules/synapse-framework/synapse/` and compiles Synapse's `instructions/`, `skills/`, and `agents/` into your target harness directories (such as `.claude/`, `.cursor/`, `.github/`, and `.gemini/`).

### Initialize Mutable Workspace State

Never edit files inside `apm_modules/`. Instead, run `/synapse-init` in your agent chat to scaffold project-local mutable state under `.synapse/`:

```text
/synapse-init
```

This creates:
* `.synapse/state.json` — Machine-readable session ledger (`objective`, `current_blockers`, `next_action`, `last_session`).
* `.synapse/handoff.md` — Human-readable 6-section session handoff (capped at 50 lines).
* `.synapse/active-roadmap.md` — Milestone checklist.
* `.synapse/context.md` — Project-specific technical stack and schema notes.
* `.synapse/memory/` — Local `project-decisions.md` and `project-quirks.md`.
* `.synapse/local-rules/` — Project-specific instruction overrides.

## Option 2: Pre-Packaged Release Archive (.zip)

For offline or air-gapped environments, install directly from a release archive:

```bash
apm install https://github.com/synapse-framework/synapse/releases/download/v2.0.0/synapse-v2.0.0.zip
```

Then run `/synapse-init` in your agent chat to scaffold `.synapse/`.

## Daily Workflow: `/resume` and `/handoff`

Once initialized, every work session follows a simple two-command loop:

### 1. Start a Session with `/resume`

At the beginning of a session, run:

```text
/resume
```

The agent resolves your repository root (`git rev-parse --show-toplevel`), reads `.synapse/state.json` and `.synapse/handoff.md` (or `state/handoff.md` inside Synapse itself), runs `git status -sb`, and outputs a concise 5-bullet briefing:

1. **Current Objective**
2. **Last Completed Work**
3. **Active Blockers / Issues**
4. **Uncommitted Changes**
5. **Immediate Next Action**

It then pauses and asks for your confirmation before editing any files.

### 2. End a Session with `/handoff`

Before closing a session or switching tasks, run:

```text
/handoff
```

The agent inspects `git status -sb` and `git diff --stat`, **overwrites** `handoff.md` (keeping it under 50 lines with the 6 required sections), updates `state.json` and `active-roadmap.md`, checks `.synapse/state/pattern-buffer.jsonl` for repeated recovery patterns, and asks whether any non-obvious tool quirks or architectural decisions should be logged to `memory/`.

See [**Session Handoffs**](/session-handoffs/) for ready-to-use templates and [**Architecture**](/architecture/) for the full directory specification.
