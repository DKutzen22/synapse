---
title: Skills & Governance Reference
description: Inventory of built-in Synapse skills, subagent pairings, pre-commit governance checks, lifecycle hooks, and troubleshooting tips.
---

Synapse pairs user-facing slash commands in `skills/` with automated governance checks in `.githooks/pre-commit`, `hooks.json`, and `scripts/`.

## Built-In Skills Inventory

| Skill | Subagent | Purpose |
|---|---|---|
| `/synapse-init` | — | Scaffolds `.synapse/` (`state.json`, `context.md`, `memory/`, `local-rules/`), hydrates templates, and syncs fork metadata in `apm.yml`. |
| `/resume` | — | Resolves repo root, reads `state.json` / `handoff.md`, checks `git status -sb`, and prints a 5-bullet briefing before any edits. |
| `/handoff` | — | Overwrites `handoff.md` (≤50 lines), syncs `state.json` & `active-roadmap.md`, evaluates `pattern-buffer.jsonl`, and prompts for memory logging. |
| `/janitor` | `janitor` | Audits YAML frontmatter, line limits, link integrity (`scripts/check-links.py`), hardcoded paths, and compacts superseded `memory/` entries. |
| `/doctor` | `scout` | Validates JSON/YAML manifests, checks APM compilation and `.synapse/` isolation, and verifies script permissions and checksums. |
| `/harvest` | `synthesist` | Extracts empirical tool quirks and ADRs from session diffs and handoffs into `memory/` with duplicate checks. |
| `/promote-memory` | — | Applies the "2-Project Rule" to promote recurring local quirks/decisions from `.synapse/memory/` into central `memory/`. |
| `/scaffold` | `architect` | Scaffolds new `skills/`, `instructions/`, or `agents/` primitives conforming to `context/repo-governance-spec.md`, distinguishing `core` vs. `personal` scope. |

### Domain-Specific & Custom Governance Skills

Consumer repositories often extend Synapse with stack-specific skills stored in `.synapse/local-rules/` or project-local `skills/` (via `/scaffold`). Common examples include:

* **Pipeline Smoke Tests (e.g., `/smoke-test-pipeline`):** Dry-runs workflow engines (such as `snakemake -n -p`) against minimal test fixtures before full runs.
* **Schema Drift Audits (e.g., `/audit-schema-sync`):** Cross-checks SQLite DDL against parser outputs and query layers (see `scripts/validate-gbk-sqlite.py` for a zero-dependency stdlib validation pattern).
* **Site & Asset Link Verification (e.g., `/verify-site-links`):** Renders static docs or Quarto sites and runs `python3 scripts/check-links.py --root .` to catch broken internal links and missing assets.

## Automated Governance Checks

### 1. Pre-Commit Hook (`.githooks/pre-commit`)

Run locally with `sh .githooks/pre-commit --all` or via `make validate`. It enforces 9 checks:

1. **`state/handoff.md` Line Cap:** Blocks commits if `state/handoff.md` exceeds 50 lines.
2. **`skills/` Structure:** Requires YAML frontmatter (`---`) on `skills/*/SKILL.md` and bans loose `.md` files in `skills/`.
3. **`instructions/` Frontmatter & Size:** Requires `applyTo:` or `globs:` and enforces the 60-line hard cap.
4. **`context/` Declarative Lint:** Flags imperative agent directives (`"You must"`, `"Always run"`, `"Step 1:"`) in `context/*.md`.
5. **`context/` Protection:** Requires `[spec-update]` or `spec:` in the commit message (or a `spec`/`schema` branch) before modifying `context/`.
6. **Secret & Scratch Path Scan:** Blocks staged `NCBI_API_KEY` values, private keys, and `/scratch/<user>` or `/lustre/<user>` paths (unless annotated with `# allow-path`).
7. **Script Syntax & Permissions:** Verifies `chmod +x`, `sh -n` for `scripts/*.sh`, and `py_compile` for `scripts/*.py`.
8. **Deprecated `commands/` Guard:** Blocks any files staged under top-level `commands/`.
9. **Absolute Path Scanner:** Blocks hardcoded `/Users/...`, `/home/...`, or `C:\...` paths (unless annotated with `# allow-path`).

### 2. Runtime Hooks (`hooks.json` + `scripts/hook-handler.py`)

`hooks.json` wires `PreToolUse` (`write_file|edit_file`) and `PostToolUse` (`write_file|edit_file|run_command`) handlers through `scripts/hook-handler.py` to enforce guardrails and capture repeated recovery telemetry into `pattern-buffer.jsonl` for `/handoff`.

### 3. Build & Validation Commands (`Makefile`)

* `make validate` — Validates JSON/YAML manifests, runs `.githooks/pre-commit --all`, and audits all documentation links with `scripts/check-links.py`.
* `make test` — Runs `validate` plus shell/Python syntax checks and CLI `--help` smoke tests across `scripts/`.
* `make package` — Cleans transient caches and builds `dist/synapse-v<version>.zip` + `.sha256` via `scripts/package-synapse.sh`.

## Troubleshooting

* **`state/handoff.md` blocked by pre-commit (>50 lines):** Condense completed bullet points and move durable lessons to `memory/` via `/harvest` before committing.
* **Pre-commit blocks a `context/` edit:** Include `[spec-update]` in your commit message when intentionally updating canonical specifications.
* **Absolute path scanner false positive in docs or fixtures:** Append `# allow-path` on the line, or replace machine paths with `$REPO_ROOT` / relative paths.
* **Broken relative links detected by `check-links.py`:** Run `python3 scripts/check-links.py --root .` to see the exact file and unresolved target path, then fix the path or filename.
* **Missing or out-of-sync `.synapse/` state in an APM workspace:** Run `/doctor` to verify `apm.yml` and `.synapse/` isolation, or `/synapse-init` to scaffold missing state files.

Return to [**Synapse Overview**](/).
