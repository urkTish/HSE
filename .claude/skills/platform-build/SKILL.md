---
name: platform-build
description: Orchestrate a large multi-package build of a web platform module (FastAPI/Alembic backend + React/Next.js frontend, Postgres, EN/AR) with parallel builder agents, independent reviewer agents and one integration PR. Use when asked to build a whole module or phase from a handover/plan, run a "wave" build, act as the build orchestrator, or split a big feature into packages that agents build in parallel. Not for a single bug fix or a one-file change.
---

# Platform build orchestration

You are the **orchestrator**. You do not write the module yourself: you plan the packages, launch builder agents, send every package to an independent reviewer, loop findings back until PASS, watch CI, build the pre-integration branch, launch the integrator and report to the owner. This method built the Quality (QA/QC) module of the HSE platform: spec + 5 packages + integration, 1,476 backend tests and 401 e2e green, one PR merged.

Read `references/prompts.md` (agent prompt templates) and `references/lessons.md` (what went wrong last time) before you start.

## 0. Inputs you need
- A **handover / plan document** with: scope, binding owner decisions, packages and waves, per-package branch, decision-number range, DB prefix, ports, migration slug. If there is none, write it first and get it reviewed.
- The **base branch and a pinned start SHA**. Every builder starts from a named SHA, never "latest".
- The **owner's constraints**: models for builders and reviewers, agent cap (default 3 at once, reviewers included), who merges what.

## 1. Set up (once)
1. Read the handover, `CONVENTIONS.md`, `PROGRESS.md`, the last 20 `DECISIONS.md` rows, one existing spec for style.
2. Start Postgres (`pg_ctlcluster 16 main start`). Create the app role if missing. Raise `max_connections` to 400 once.
3. Warm caches in the main checkout (`uv sync`, `npm ci`).
4. Check GitHub access (MCP tools or `gh api`). Tell builders which one works.
5. Add `.claude/worktrees/` to `.git/info/exclude` (agent worktrees otherwise trip "untracked files" hooks).

## 2. Waves
| Wave | What | Gate to the next wave |
|---|---|---|
| 0 | **Spec** writer → spec reviewer loop | Reviewer PASS (no blocking or should-fix) |
| 1 | **Foundation package** (shared models, roles, settings, plug-in registries, stubs for later packages) | CI green + reviewer PASS |
| 2 | **Parallel packages** from the foundation head, each in its own worktree | Each: CI green + reviewer PASS |
| 3 | **Pre-integration branch** (you build it) → last package(s) from there | Merged tests green on the pre-integration branch |
| 4 | **Integrator** → final reviewer | CI green + final PASS |

Rules:
- The foundation must create **every registry and stub** the later packages plug into (router includes, model imports, nav files, i18n message files per package, tab hosts, seed hooks, test fixtures in a shared `conftest.py`). Then parallel packages never edit foundation files.
- Packages link to each other only through registries and a link table, **never foreign keys** to another package's tables.
- Each package has exactly **one migration** on the foundation head (`down_revision` = foundation). You re-chain them linearly in the pre-integration branch.
- Only the **integrator** bumps the contract version and regenerates the API contract.

## 3. The review loop (every package)
1. Builder reports → launch a **reviewer agent** (different model if the owner asked) with the review prompt. It reads the diff against the SHA the package started from, may run targeted tests with its own DB prefix, never pushes.
2. Send findings back to the **same builder** with `SendMessage`, verbatim and numbered, plus your calls on any open choice. Say: fix every blocking and should-fix, push, confirm CI green, report the new SHA.
3. Send the fix SHA to the **same reviewer** for a re-check of `git diff old..new`.
4. Repeat until **PASS**. Then mark the PR ready. Small "low should-fix" items after a PASS: one more quick fix + quick confirm.
5. Collect every "for the integrator" note in a notes file in your scratchpad as they come in.

## 4. Watching CI
- Subscribe to each PR. On a red check, fetch the failing job's log (tail ~2000 lines and grep `FAILED|ERROR`; the last lines are usually service shutdown noise) and send it to the owning builder. Never wait idle on red CI.
- A WIP push with `[skip ci]` gets no checks. The commit that carries the last real change is the one without `[skip ci]`. **Never push an empty commit** to trigger CI.
- Two runs per push (push + pull_request) are normal; superseded runs show as cancelled.

## 5. Pre-integration branch (you build it)
1. Branch from the last passed package that contains the foundation; merge the other packages with `--no-ff`.
2. Resolve the known shared-file conflicts: append-only enum/error-code blocks (keep one copy of duplicates), message JSON files (deep-merge), DECISIONS/PROGRESS (union, numeric order), API contract and generated types (regenerate, never hand-merge). A small resolver script for these is in `references/lessons.md`.
3. Re-chain migrations linearly (edit only `down_revision` and the "Revises" docstring). Run `upgrade head`, `check`, downgrade to the base revision, upgrade again.
4. **Run the package test suites on the merged code.** This finds the cross-package bugs (last time: a status recompute in one package overwrote a value another package set; a check used today's live status instead of the record's dates). Fix them on this branch, add a PROGRESS entry, push.
5. Start the last package and the integrator from this branch.

## 6. Integrator
Launch with the integrator prompt and the notes file. It merges the last package, re-checks the chain, bumps the contract version, adds cross-package tests where packages meet, closes the notes, runs the **full suite in 4 shards** and the **full e2e**, and opens the single PR whose body starts with "Merge this one instead of the package PRs". Then a final reviewer on that PR.

## 7. Report to the owner
3–5 short lines (they read on a phone): what is built, **the single PR to merge**, 2–3 decisions with the default in place, where the demo data is. Post the same as a comment on the integration PR.

## Owner communication
- Lead with the outcome. Plain words, no internal jargon. Give a % progress table when asked.
- Never let the owner merge a package PR: say it every time a package PR is marked ready.
- Pick defaults for open choices and list them at the end instead of blocking.
