---
title: Session Handoffs & State Templates
description: Copy-pasteable templates and concrete examples for state/handoff.md, state/active-roadmap.md, and .synapse/state.json.
---

Synapse keeps session continuity crisp by enforcing strict, compact schemas for state files. Instead of appending endless session transcripts, `/handoff` **overwrites** `handoff.md` with the current truth and updates `active-roadmap.md`.

## `state/handoff.md` Template

`handoff.md` is **overwrite-only**, has a **hard cap of 50 lines** (enforced by `.githooks/pre-commit`), and must use the **6 standard sections** below:

```markdown
# Session Handoff State

## Active Repo & Branch
* **Repo:** <repo-name>
* **Branch:** <current-branch>
* **Last Updated:** YYYY-MM-DD HH:MM

## Current Objective
* <Single concise sentence describing the active goal>

## Completed This Session
* <Concrete item completed and verified>
* <Second concrete item completed>

## Blockers / Failing Checks
* None. (Or exact failing command / error message)

## Next Concrete Action
* <The single most specific next step to execute on /resume>

## Modified Files
* `<path/to/file1>`, `<path/to/file2>`
```

### Concrete Example (`state/handoff.md`)

```markdown
# Session Handoff State

## Active Repo & Branch
* **Repo:** Synapse (`.agents`)
* **Branch:** `main`
* **Last Updated:** 2026-11-23 13:16

## Current Objective
* Release v2.0.0 of Synapse: bump version, synchronize documentation, tag, and push.

## Completed This Session
* Bumped framework package version to `2.0.0` in `apm.yml`, `README.md`, and `skills/synapse-init/SKILL.md`.
* Synchronized all directory READMEs to match the current fork-ready, multi-agent architecture.
* Verified schema validation, link auditing (83 links passed), pre-commit governance, and package building.

## Blockers / Failing Checks
* None. Ready to commit, tag v2.0.0, and push.

## Next Concrete Action
* Commit all staged changes, tag `v2.0.0`, and push to remote.

## Modified Files
* `apm.yml`, `README.md`, `skills/synapse-init/SKILL.md`, `state/handoff.md`
```

## `state/active-roadmap.md` Template

`active-roadmap.md` tracks multi-session milestones using standard Markdown checkboxes (`- [ ]` / `- [x]`). Prune or archive completed phases periodically so the file stays focused on active work.

```markdown
# Active Roadmap & Milestone Tracker

---

### Phase 1: Core Infrastructure
- [x] Initialize `.synapse/` or `.agents/state/` tracking
- [x] Configure pre-commit governance hooks
- [ ] Add automated integration test suite

---

### Phase 2: Documentation & Release
- [ ] Author user-facing documentation in `docs/`
- [ ] Tag and publish release
```

## `.synapse/state.json` Template (APM Workspaces)

When using APM, `/synapse-init` scaffolds `.synapse/state.json` alongside `.synapse/handoff.md`. `/handoff` keeps `last_session`, `objective`, `current_blockers`, and `next_action` synchronized:

```json
{
  "framework": "synapse",
  "version": "2.0.0",
  "initialized_at": "2026-11-21T21:30:00Z",
  "last_session": "2026-11-21T21:30:00Z",
  "objective": "Project initialization and environment setup",
  "current_blockers": "None",
  "next_action": "Run /resume to begin first active development session",
  "modified_files": [],
  "active_agent": "coordinator"
}
```

## Handoff Best Practices

* **Be specific in `Next Concrete Action`:** Write `"Run pytest tests/test_parser.py and fix the null-date edge case"` rather than `"Continue testing"`.
* **Never append to `handoff.md`:** Always replace the previous session's contents so the file remains under 50 lines.
* **Promote durable lessons out of `state/`:** If you solved a non-obvious tool bug or made an architectural decision, log it via `/harvest` or `/promote-memory` into `memory/` rather than keeping it in `handoff.md`.

For the full lifecycle contract, see [**Architecture**](/architecture/) and [**Skills & Governance**](/skills-and-governance/).
