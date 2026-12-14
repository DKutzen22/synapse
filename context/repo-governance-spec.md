# Synapse Repository Governance Specification

This document provides the formal structural and operational specification for the Synapse
repository. It serves as the single source of truth for repository layout, lifecycle contracts,
frontmatter schemas, and APM workspace isolation across all integrated harnesses.

---

## 1. Folder Contract Table

| Folder | Purpose | Read Trigger | Write Trigger | Lifespan | Line Limit | Allowed Content | Banned Content |
|---|---|---|---|---|---|---|---|
| `instructions/` | Always-on behavioral guardrails and APM instructions | Auto-evaluated on file matching `applyTo` / `globs` | New cross-cutting standard or project convention | Permanent | ≤45 lines (hard cap 60) | Scoped YAML frontmatter (`applyTo`, `globs`), deterministic constraints | Catch-all `**/*` without justification, narrative tutorials, tool output quirks |
| `skills/` | Modular session workflows and AgentSkills capabilities | Intent match on description OR explicit `/<name>` invocation | New domain runbook or repeatable workflow | Permanent | None (modular sections) | Procedural checklists, CLI flags, troubleshooting tables in `<name>/SKILL.md` | Loose `.md` files at `skills/` root, non-standard directory layouts |
| `agents/` | Isolated subagent definitions with scoped tooling | Delegated execution via agent orchestration tool | New specialized subagent role or persona | Permanent | ≤80 lines | YAML frontmatter (`description`, `tools`), review checklists, scope definitions | Hardcoded credentials, unrestricted tool allocations |
| `context/` | Canonical passive reference data, schemas, and resource profiles | Triggered by gated rules (`instructions/memory-protocol.instructions.md`) | Formal specification change or schema migration | Permanent | None (normative) | DDL scripts, lookup tables, column mapping dictionaries, hardware tiers | Imperative agent instructions ("You must", "Always run", "Step 1:") |
| `memory/` | 3-Tier memory: Tier 2 starter templates/hydrated files & Tier 3 local ADRs/quirks | Scoped rule triggers (`instructions/memory-protocol.instructions.md`) | Discovery of new tool quirks, parser bugs, or accepted ADRs | Append-Only & Archive | None (itemized entries) | Structured ADRs (`ADR-NNN`), tool quirks, `*.template.md`, `archive/` | Speculative advice, unverified bug notes, overwriting existing decisions |
| `state/` | Ephemeral working memory for inter-session continuity | Session start (`/resume`) or rule gate (`instructions/state-continuity.instructions.md`) | Session conclusion (`/handoff`) or milestone transition | Overwrite-Only | Hard cap 50 lines (`handoff.md`) | Fixed 6-section handoff schema, checkbox roadmap tracking (`active-roadmap.md`) | Unbounded append logs, scratch files without `.tmp` suffix, commit logs |
| `scripts/` | Zero-dependency repository tooling, packaging, and verification scripts | Automated workflows (`/janitor`, Git hooks, CI) | New repo management or verification utility | Permanent | None (modular) | POSIX `sh` (`set -eu`) and Python 3 stdlib CLI scripts supporting `--help` | External dependencies (pip/virtualenvs), non-executable scripts, analysis pipelines |

> [!NOTE]
> **Instructions & Primitives:** APM natively deploys from `instructions/`. For Antigravity compatibility, `rules.json` points directly to `instructions`.

---

## 2. Frontmatter & Naming Schemas

### A. Instructions (`instructions/<kebab-case-name>.instructions.md`)
* **Path Pattern:** `instructions/[a-z0-9-]+.instructions.md`
* **Size Constraint:** Target ≤45 lines; absolute maximum 60 lines.
* **Frontmatter Schema:**
  ```yaml
  ---
  description: Concise purpose statement
  applyTo: "pattern/one/**, pattern/two/*.ext"
  globs: "pattern/one/**, pattern/two/*.ext"
  ---
  ```
* **Constraints:** Must declare specific globs using comma-separated strings. Catch-all `**/*` is prohibited unless explicitly justified. Use relative file references to consult context specs and tool quirks.

### B. Skills (`skills/<kebab-case-name>/SKILL.md`)
* **Path Pattern:** `skills/[a-z0-9-]+/SKILL.md`
* **Hierarchy:** Every skill must reside in a dedicated subdirectory. Loose `.md` files in `skills/` root are invalid (except `skills/README.md`).
* **Frontmatter Schema:**
  ```yaml
  ---
  name: kebab-case-name
  description: >
    Concise explanation of purpose and triggers.
    Trigger with /<kebab-case-name> or ask to run <task>.
  ---
  ```
* **Scope:** Encompasses both memory playbooks (e.g. `promote-memory`) and callable workflows (`janitor`, `resume`, `handoff`, `synapse-init`).

### C. Scripts (`scripts/<name>.<ext>`)
* **Path Pattern:** `scripts/[a-z0-9_-]+\.(sh|py)`
* **Zero Dependencies:** Strictly POSIX `sh` (`set -eu`) or Python 3 standard library (`sqlite3`, `pathlib`, `re`, `argparse`, `sys`).
* **CLI Contract:** Executable (`chmod +x`), implements `--help` / `-h`, exits `0` on success and `1` on failure.

### D. Agents (`agents/<kebab-case-name>.md`)
* **Path Pattern:** `agents/[a-z0-9-]+.md`
* **Frontmatter Schema:**
  ```yaml
  ---
  name: kebab-case-name
  description: Specialized subagent role and domain focus
  subagent: true
  mainAgent: false
  model: "pro"  # "pro", "flash", or "flash_lite"
  tools:
    - tool_name_1
    - tool_name_2
  ---
  ```
* **Constraints:** Declare explicit tools, `subagent: true`, and model routing tier. Scoped role only.

### E. Context (`context/<kebab-case-name>.<ext>`)
* **Allowed Extensions:** `.sql`, `.md`, `.json`, `.yaml`
* **Style:** Declarative, passive reference specifications and lookups.
* **Forbidden Elements:** Direct second-person imperatives (`"You must"`, `"Always run"`, `"Step 1:"`).

### F. Memory (`memory/<kebab-case-name>.md`)
* **Access Mode:** Append-only (active ledgers) and non-destructive archival (`memory/archive/`).
* **3-Tier Hierarchy:**
  - **Tier 1:** Scoped instruction rules (`instructions/`).
  - **Tier 2:** Git-backed cross-project user profile (`memory/user-profile.md`) and negative guardrails (`memory/anti-patterns.md`).
  - **Tier 3:** Repo-local architecture decisions (`project-decisions.md`) and quirks (`project-quirks.md`).
* **Structure:**
  - Architecture decisions: Strict ADR format (`Status`, `Context`, `Decision`, `Consequences`).
  - Empirical tool quirks: Categorized entries (`Quirk`, `Failure Mode`, `Workaround`).
* **Validation & Compaction:** Prior check for duplicate entries required before appending. Non-destructive compaction moves superseded entries into `memory/archive/YYYY-MM.md`.

### G. State Files
* **`state/handoff.md`:** Overwrite-only, hard cap of 50 lines, 6 mandatory headers.
* **`state/active-roadmap.md`:** Markdown task items (`- [ ]` / `- [x]`) pruned periodically.

---

## 3. Relative-Path Portability Rule

To guarantee multi-repo interoperability across diverse user environments and continuous integration runners, all repository components must strictly adhere to the **Relative-Path Rule**:

1. **Zero Machine-Specific Absolute Paths:**
   - Never write `/Users/...`, `/home/...`, or `C:\...` paths into any generated symlink, JSON manifest, rule, skill, root pointer (`GEMINI.md`/`CLAUDE.md`), or documentation file.
   - Hardcoded paths are blocked by `.githooks/pre-commit` and flagged by `/janitor` (unless explicitly annotated with `# allow-path`).

2. **Dynamic Root Resolution Contracts:**
   - **Static Context & Schemas (`context/*`):** Helper scripts must resolve canonical specs relative to `Path(__file__).resolve().parent.parent / "context"`.
   - **Ephemeral State & Working Memory (`.synapse/`, `state/*`, `memory/*`):** Agents must determine the project root via `git rev-parse --show-toplevel` and read/write `.synapse/state.json`, `.synapse/handoff.md`, `.synapse/active-roadmap.md`, and `.synapse/memory/` (or `state/` and `memory/` inside Synapse itself). Never write into `apm_modules/`.

---

## 4. Consumer Workspace Contract (APM + `.synapse/`)

Synapse standardizes on **APM (Agent Package Manager)** for distribution and **`.synapse/`** for project-local mutable state:

```text
[ Consumer Repository Root: <target>/ ]
  ├── apm.yml                        # Declares synapse-framework/synapse dependency & target harnesses
  ├── apm.lock.yaml                  # Version-locked APM dependency manifest
  ├── apm_modules/                   # READ-ONLY: Immutable Synapse package cache
  ├── .claude/ .cursor/ .github/ ... # GENERATED: Native harness files compiled by `apm install`
  └── .synapse/                      # COMMITTED: Mutable project-local state & memory (/synapse-init)
      ├── state.json                 # Machine-readable session ledger
      ├── handoff.md                 # Overwrite-only session handoff (≤50 lines)
      ├── active-roadmap.md          # Milestone checklist
      ├── context.md                 # Project-specific technical stack & schemas
      ├── local-rules/               # Repo-specific instruction overrides
      └── memory/
          ├── project-decisions.md   # Tier 3: Local ADRs (append-only)
          └── project-quirks.md      # Tier 3: Local tool quirks (append-only)
```

### Isolation Rules
1. **Immutable Package Cache (`apm_modules/`):** Never edit files inside `apm_modules/synapse-framework/synapse/`. Upgrades run cleanly via `apm update`.
2. **Generated Harness Targets:** `.claude/`, `.cursor/`, `.github/`, `.gemini/`, `rules/`, and `skills/` are compiled by `apm install` from `apm.yml`.
3. **Mutable Project State (`.synapse/`):** Created once by `/synapse-init` and committed to the consumer repository so session handoffs and project decisions travel with the codebase.
