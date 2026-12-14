---
title: Synapse Overview
description: What Synapse is, who it is for, and how it prevents context drift and preserves working state across AI coding sessions.
---

**Synapse** is a lightweight, memory-driven multi-agent framework for AI coding assistants and the developers who work with them across multiple sessions. It gives your repositories a structured, version-controlled memory and session-handoff layer so every new agent session picks up exactly where the last one left off.

## The Problem Synapse Solves

AI coding sessions are stateless by default. When a chat window fills up, a terminal closes, or you switch tools (for example, from Cursor to Claude Code or Antigravity), two things break down:

1. **Context Drift:** A fresh agent has no idea what branch work is in progress, what just broke, or what the next agreed-upon step is. It wastes tokens re-reading files or, worse, undoes recent decisions.
2. **Repeated Mistakes ("Lost Scar Tissue"):** Non-obvious tool quirks, schema gotchas, and architectural decisions discovered in Tuesday's session are forgotten by Wednesday unless they are captured in a structured, searchable place.

Synapse solves both problems by separating **ephemeral session state** (`state/`), **append-only empirical memory** (`memory/`), **passive technical specs** (`context/`), **scoped behavioral guardrails** (`instructions/`), and **repeatable slash-command workflows** (`skills/`).

## Who Synapse Is For

* **Developers managing multi-session projects:** Keep a crisp, machine-readable and human-readable handoff ledger (`handoff.md` and `active-roadmap.md`) inside every repository.
* **Teams using multiple AI harnesses:** Package and deploy the same rules, skills, and subagent personas across **Antigravity**, **Claude Code**, **Cursor**, **GitHub Copilot**, **Gemini CLI**, and **Agent Skills** via APM (`apm.yml`).
* **AI coding agents:** Follow deterministic entrypoints (`/resume`, `/handoff`, `/janitor`, `/doctor`) and scoped rules that prevent hallucinated paths, bloated context files, and accidental spec edits.

## Core Design Principles

* **State Continuity Over Raw Logs:** [`state/handoff.md`](/session-handoffs/) is strictly overwrite-only and capped at 50 lines with 6 fixed sections, giving every new session an instant, high-signal briefing.
* **3-Tier Memory Isolation:** Global rules (`instructions/`), cross-project user preferences (`memory/user-profile.md`, `memory/anti-patterns.md`), and project-local decisions (`project-decisions.md`, `project-quirks.md`) stay cleanly separated.
* **Command vs. Execution Separation:** User-facing [skills](/skills-and-governance/) (`skills/*/SKILL.md`) parse intent and validate state, then delegate heavy or isolated work to specialized subagents (`agents/*.md`).
* **Zero-Dependency Tooling:** Verification scripts in `scripts/` use only POSIX `sh` and Python 3's standard library, so governance checks run identically on laptops, CI runners, and air-gapped HPC clusters.

## Documentation Map

* [**Getting Started**](/getting-started/) — Install Synapse via APM, initialize `.synapse/` in your repository, and run your first `/resume` and `/handoff` cycle.
* [**Architecture**](/architecture/) — Full directory specification, APM + `.synapse/` topology, `instructions/` invariants, and `SKILL.md` / `agents/*.md` frontmatter schemas.
* [**Session Handoffs**](/session-handoffs/) — Copy-pasteable templates and concrete examples for `state/handoff.md`, `state/active-roadmap.md`, and `.synapse/state.json`.
* [**Skills & Governance**](/skills-and-governance/) — Reference inventory of built-in skills, subagent pairings, pre-commit checks, and troubleshooting tips.
