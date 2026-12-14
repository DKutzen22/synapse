---
title: Architecture & Specification
description: Complete .agents/ and state/ directory layout, instruction invariants, SKILL.md frontmatter conventions, and subagent dispatch rules.
---

Synapse's structure is governed by [`context/repo-governance-spec.md`](../context/repo-governance-spec.md). Every directory has a strict lifecycle contract, read/write trigger, and size boundary so context stays high-signal and predictable.

## Repository Directory Layout

| Directory | Purpose | Lifecycle | Size Limit |
|---|---|---|---|
| `instructions/` | Always-on behavioral guardrails and APM rules | Permanent | ≤45 lines target (60 max) |
| `skills/` | Modular slash-command workflows (`<name>/SKILL.md`) | Permanent | Modular sections |
| `agents/` | Isolated subagent personas with scoped tools | Permanent | ≤80 lines |
| `context/` | Passive technical specs, schemas, and governance rules | Immutable (spec-gated) | None |
| `memory/` | 3-tier append-only ADRs, quirks, user profile, anti-patterns | Append-only & `archive/` | Itemized entries |
| `state/` | Ephemeral working memory (`handoff.md`, `active-roadmap.md`) | Overwrite-only | ≤50 lines (`handoff.md`) |
| `scripts/` | Zero-dependency POSIX `sh` and Python 3 stdlib tooling | Permanent | Executable (`+x`), `--help` |

Root manifests (`apm.yml`, `AGENTS.md`, `hooks.json`, `rules.json`, `skills.json`, `agents.json`, `mcp.json.template`) wire these directories into APM and supported harnesses (`antigravity`, `agent-skills`, `claude`, `cursor`, `copilot`, `gemini`).

## Consumer Workspace Topology (APM + `.synapse/`)

Synapse standardizes on APM for distributing shared primitives and `.synapse/` for storing mutable project state:

```text
<target-repo>/
├── apm.yml                        # Declares synapse-framework/synapse & target harnesses
├── apm.lock.yaml                  # Version-locked dependency manifest
├── apm_modules/                   # READ-ONLY: Immutable Synapse package cache
├── .claude/ .cursor/ .github/ ... # GENERATED: Native harness targets compiled by APM
└── .synapse/                      # COMMITTED: Mutable project-local state (/synapse-init)
    ├── state.json                 # Machine-readable session ledger
    ├── handoff.md                 # Overwrite-only session handoff (≤50 lines)
    ├── active-roadmap.md          # Milestone checklist
    ├── context.md                 # Project-specific technical stack & schemas
    ├── local-rules/               # Repo-specific instruction overrides
    └── memory/
        ├── project-decisions.md   # Tier 3: Local ADRs (append-only)
        └── project-quirks.md      # Tier 3: Local tool quirks (append-only)
```

## `instructions/` Invariants

Instruction files live at `instructions/<kebab-case-name>.instructions.md` and are automatically evaluated when active files match their glob patterns.

### Required Frontmatter

```yaml
---
description: Concise purpose statement
applyTo: "src/**, scripts/**"
globs: "src/**, scripts/**"
---
```

### Core Rules & Invariants

1. **Scoped Globs Only:** Both `applyTo` and `globs` must specify comma-separated path patterns. Catch-all `**/*` is prohibited unless explicitly justified (such as `portable-path.instructions.md`).
2. **Line Cap:** Target ≤45 lines; pre-commit blocks any instruction file exceeding 60 lines. Move long playbooks to `skills/` and tool bugs to `memory/`.
3. **Built-In Instructions:**
   * `state-continuity.instructions.md` — Requires reading `state.json` / `handoff.md` before multi-file edits.
   * `memory-protocol.instructions.md` — Gates schema/interface changes on `context/` and `memory/` review.
   * `memory-discipline.instructions.md` — Enforces append-only, deduplicated ADR and quirk entries.
   * `synapse-governance.instructions.md` — Enforces lifecycle contracts across all Synapse directories.
   * `subagent-autonomy.instructions.md` — Enforces skill-to-subagent dispatch separation.
   * `portable-path.instructions.md` — Bans machine-specific absolute paths (`/Users/...`, `/home/...`, `C:\...` `# allow-path`).

## `SKILL.md` Frontmatter & Trigger Conventions

Every skill must reside in its own directory: `skills/<kebab-case-name>/SKILL.md`. Loose `.md` files in `skills/` root (other than `skills/README.md`) fail pre-commit validation, and the legacy top-level `commands/` directory is banned.

```yaml
---
name: my-workflow
description: >
  Concise explanation of purpose and triggers.
  Trigger with /my-workflow or ask to run <task>.
scope: core  # optional: "core" or "personal"
---

# /my-workflow

## Execution Steps
1. Resolve repo root via git rev-parse --show-toplevel.
2. Execute deterministic steps or delegate to a subagent.
```

* **Triggers:** Skills activate either by explicit `/<name>` slash invocation or by intent matching against `description`.
* **Dispatch Principle:** **Skills trigger subagents; subagents never trigger skills.** User-facing commands live in `skills/*/SKILL.md` and delegate isolated execution to `agents/*.md`.

## Subagent Frontmatter (`agents/*.md`)

Subagents define isolated worker personas with explicit model routing and tool permissions (≤80 lines):

```yaml
---
name: janitor
description: Governance audit specialist validating frontmatter, line limits, and links.
subagent: true
mainAgent: false
model: "flash"  # "pro", "flash", or "flash_lite"
tools:
  - read_file
  - run_command
---
```

Canonical pairings include `/scaffold` → `architect`, `/harvest` → `synthesist`, `/janitor` → `janitor`, and `/doctor` → `scout`. See [**Skills & Governance**](/skills-and-governance/) for the complete inventory.
