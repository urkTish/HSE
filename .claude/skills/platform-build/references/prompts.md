# Agent prompt templates

Fill every `<…>`. Give each builder the shared rules (A) with its own values. Put long shared rules in a file and point the agent at it, so prompts stay short and identical across packages.

## A. Shared rules (every builder and the integrator)

```
Repo <owner/repo>. Read <handover>, CONVENTIONS.md, PROGRESS.md, the last 20 rows of DECISIONS.md and <spec> (your part in full, the rest skimmed).
Git: create branch <branch> from <pinned SHA>. Push after every working step (WIP commits with [skip ci]; the commit that carries the last real change is without it; never empty commits; never force-push; never `git add -A`).
Open a draft PR against <base branch> right after the first push (<GitHub tool or `gh api`>). PR body starts with: "<package statement, e.g. Built on <SHA>; not to be merged alone; the owner merges only the integration PR>". Never merge, close or mark ready any PR. Do not subscribe; the orchestrator does.
Commit trailer: <attribution lines>. PR body ends with: <footer>. No model names elsewhere.
Machine is shared: Postgres localhost:5432, never restart it; only DBs prefixed <prefix>; ports <api>/<web>; kill only your own PIDs, never `pkill -f`; keep disk modest (drop scratch DBs, delete build output after use).
Checks before the final push: lint, format check, type check, migration upgrade + check + downgrade/upgrade round trip, contract check (regenerate the contract, leave the version alone), your new tests plus the existing tests of every module you touch, frontend lint/typecheck/i18n parity/build, e2e for your screens. Do not run the full suite; CI does. Then confirm CI green on your PR.
Tests never depend on today's date (clock fixtures). Do not bump the contract version. Decisions only in <range>. One migration: revision <rev>, down_revision <head>. EN and AR for every string, RTL checked. Reuse existing services before adding new ones.
If new seed data changes counts that existing tests assert, fix those tests and say so.
When done: final push, update the PR body, report: branch, PR URL, last SHA, CI state, what was built per spec item / acceptance criterion (and what is not), migrations, decisions, shared files touched outside your plug-ins, deviations, what the owner must decide. Do not mark the PR ready.
If review findings come back through the orchestrator: fix every blocking and should-fix (or answer why not, with evidence), push, report again.
```

## B. Spec writer
Domain-expert persona + "write <spec path> in the structure and depth of <existing spec>: roles, records and fields, statuses with full transition tables (From → To | Who | Condition / error code), rules with IDs, screens per device, notifications, KPIs with formulas, exports, AI tools, testable acceptance criteria, seed data appendix, open questions with defaults". Require an explicit **package boundary table** (tables, backend files, route folders per package) and a **"stubs the foundation creates"** list.

## C. Spec reviewer
"Do not edit. Check: every handover scope item covered and mapped to a package; nothing out of scope; owner decisions respected; rules have IDs; full transition tables; acceptance criteria testable **by the package that owns them alone**; reuse claims real (names exist); no duplicate tables; package boundaries allow parallel builds; formulas correct (recompute worked examples); seed plan does not break existing tests. Findings most severe first: severity (blocking / should-fix / nit), section + rule ID, problem, exact change. End with PASS or FAIL."

## D. Package builder
"You build package <name>: <title>. Requirements: <spec part> (binding). Others build <other packages> in parallel on the same head; stay inside your part and your plug-in files; link to other packages only through registries / the link table." + shared rules (A).

## E. Code reviewer
"Review PR <n> (branch <b>, head <sha>): read `git diff <start SHA>...origin/<b>`. Check with file:line evidence: every rule and acceptance criterion implemented and tested (list missing by ID); state transitions; permissions per role and scope; responsible-person / segregation checks; profile gating; local-time dates; numbering races; cross-record links; calculations; authorisation on every endpoint; scoping in SQL; uploads through the attachment service; privacy masking for read-only viewers; reuse; migration matches models, downgrade, indexes; EN/AR parity and RTL; deterministic tests (no wall clock, including frontend date defaults); conventions; edits outside the package's plug-ins. You may run targeted tests (DB prefix rv_<pkg>_, your own ports) unless the machine is busy; do not push or comment. Findings most severe first, end with PASS (no blocking or should-fix left) or FAIL. Recommend on each builder deviation."

Re-check message: "The builder pushed <sha> fixing <list>. Read `git diff <old> <new>`, verify each, report fixed / not fixed per item, new findings, PASS or FAIL."

## F. Integrator
"Integrate packages into one branch the owner merges in one go. Inputs: <branches, PRs, SHAs>; notes file <path> (act on each note and say what you did). Create <integration branch> from <pre-integration branch>, merge <last package> with --no-ff, merge the latest base. Confirm the migration chain is linear; upgrade, check and downgrade round trip. Bump the contract version to <x> and regenerate the contract and types. Keep all i18n keys, nav entries, seed data; DECISIONS in numeric order plus one integration decision in <range>; one PROGRESS section per package plus integration. Add cross-package tests where packages meet. Run the full backend suite in 4 shards and the full e2e. Draft PR body starts with 'Merge this one instead of the package PRs' and lists them. Report: PR, SHA, chain, conflicts, defects fixed, shard totals, e2e totals, what the owner must decide (≤ 6, most important first, each with its default)." + shared rules (A).

## G. Final reviewer
Code reviewer (E) scoped to the integration-only diff plus a skim of the whole PR for out-of-place files, secrets or debug code; confirm nothing from the packages was lost (registries, nav, i18n, seeds, decisions) and that the existing (non-module) behaviour is unchanged.
