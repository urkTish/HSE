# Lessons from the Quality module build (phase 8)

## Things that went wrong, and the rule that prevents them
| What happened | Rule |
|---|---|
| A package PR was merged by the owner two minutes after it opened, at a WIP commit. | Every package PR body says "not to be merged alone". Remind the owner each time a package PR is marked ready. If it happens anyway, do not revert on your own: build forward and open a "part 2" PR for the rest. |
| The session disk allowance filled (each worktree ~3 GB with node_modules/.venv/.next, plus test-template DBs); Postgres stopped and a builder lost its checks. | After each package passes, delete `node_modules`, `.venv`, `.next` in its worktree (check `git status` clean and pushed first) and drop its `<prefix>*` databases. Watch `df -h /`. |
| Q0 acceptance criteria needed records only later packages create, so Q0 could not test them alone. | Spec reviewer checks every acceptance criterion is testable by its owning package alone. |
| A later package edited the foundation's test fixtures. | Foundation puts shared fixtures in a package-neutral `tests/<module>/conftest.py`. |
| Cross-package bugs only showed on merged code (a status recompute overwrote another package's manual status; a date check used today's live status). | Run every package's tests on the pre-integration branch before starting the last package. |
| A test fixture `pop()`ed another package's registry entry for the rest of the test process. | Fixtures that change registries must restore them. |
| A builder pushed an empty commit to start CI. | Never empty commits: the last commit with real changes is the one without `[skip ci]`. |
| e2e default month used `new Date()`; would break on the 1st of the next month. | Reviewer checks frontend date defaults too; pass the period in the URL in e2e. |
| An agent kept being cut off before its CI went green. | Stop it (TaskStop) and launch a fresh agent with a "finish only" prompt that lists exactly what is done and what is left. |
| The CI log tail was only DB shutdown noise. | Fetch ~2000 lines and grep `FAILED|ERROR`. |
| Hard-coded recipients (fixed position codes) crept into the spec. | All recipients and approvers resolve through the editable responsible-person matrix. |

## Shared files that always conflict
Append-only error-code enum, EN/AR message JSON, offline outbox kind union, DECISIONS, PROGRESS, API contract, generated client types. Resolve with this script (save outside the repo), then regenerate the contract and types:

```python
"""Resolve union-style merge conflicts: JSON deep-merge (ours wins on clashes, reported),
text files keep ours then theirs, .py files drop duplicate `NAME =` lines, generated files take ours."""
import json, subprocess, sys
repo = sys.argv[1]
def git(*a): return subprocess.run(["git","-C",repo,*a],capture_output=True,text=True,check=True).stdout
def deep(a,b,p=""):
    for k,v in b.items():
        if k in a:
            if isinstance(a[k],dict) and isinstance(v,dict): deep(a[k],v,f"{p}.{k}")
            elif a[k]!=v: print(f"clash {p}.{k}: keeping ours",file=sys.stderr)
        else: a[k]=v
    return a
def union(text,dedupe):
    out,ours,theirs,st=[],[],[],None
    for l in text.splitlines(keepends=True):
        if l.startswith("<<<<<<< "): st,ours,theirs="o",[],[]
        elif l.startswith("=======") and st=="o": st="t"
        elif l.startswith(">>>>>>> ") and st=="t":
            names={s.split("=")[0].strip() for s in ours if "=" in s}
            out+=ours+[t for t in theirs if not (dedupe and "=" in t and t.split("=")[0].strip() in names)]; st=None
        elif st=="o": ours.append(l)
        elif st=="t": theirs.append(l)
        else: out.append(l)
    return "".join(out)
for f in filter(None,git("diff","--name-only","--diff-filter=U").split()):
    path=f"{repo}/{f}"
    if f.endswith(".json"):
        open(path,"w",encoding="utf-8").write(json.dumps(deep(json.loads(git("show",f":2:{f}")),json.loads(git("show",f":3:{f}"))),ensure_ascii=False,indent=2)+"\n")
    elif f.endswith((".yaml","schema.d.ts")): open(path,"w",encoding="utf-8").write(git("show",f":2:{f}"))
    else: open(path,"w",encoding="utf-8").write(union(open(path,encoding="utf-8").read(),f.endswith(".py")))
```

## Numbers to plan with
- Full CI run (backend + frontend with e2e): ~55–60 min. Plan review loops around it.
- A package builder: 2–5 h. A reviewer: 15–35 min. A re-check: 3–10 min.
- 4 CPU / 15 GB machine: at most 3 agents at once; a reviewer launched while 3 builders run runs no tests.

## Delivery options once built (for the owner)
- **Try it**: GitHub Codespaces from the repo (`.devcontainer`), or a portable Windows bundle (`portable/`, Go launcher + portable Postgres/Python/Node, built and smoke-tested on a Windows runner).
- **Run it for real**: `deploy/oracle/` (Oracle Always Free ARM + Cloudflare Tunnel + Access, nightly backups, `update.sh`), tested on an arm64 runner.
