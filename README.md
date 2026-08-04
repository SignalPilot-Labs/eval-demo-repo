# SignalPilot eval demo repo

A complete, runnable **eval set** for SignalPilot — copy it, point it at your own
warehouse, and replace the tasks with questions your team actually asks.

An eval set is a git repository. SignalPilot clones it, runs each task as a
graded agent in a sandbox, and scores the answers. Everything the harness needs
is in this repo: the manifest, the prompts, the gold values, the per-task setup
scripts, and the writeups the UI renders.

Full documentation: **[SignalPilot docs → Evals](https://github.com/SignalPilot-Labs/SignalPilot/tree/main/docs/docs/evals)**

---

## Layout

```
eval.json                     # the manifest: metadata + every task, with gold values
prompts/<task-id>.txt         # the question, phrased the way a person would ask it
docs/<task-id>.md             # writeup rendered on the Evals page (optional)
tasks/<task-id>/setup.sh      # per-task setup, write tasks only (optional)
tasks/<task-id>/teardown.sh   # per-task teardown, write tasks only (optional)
CLAUDE.md                     # instructions handed to the graded agent (optional)
```

Only `eval.json` is required. Everything else is referenced from it.

## The manifest

```json
{
  "name": "northwind",
  "description": "Northwind RCM warehouse — 10 silent data-quality defects + controls.",
  "project_repo": "https://github.com/kiwi0401/northwind-eval-project",
  "defaults": { "tolerance": 0.15, "class": "read" },
  "setup": { "timeout_seconds": 900 },
  "tasks": [ ... ]
}
```

`project_repo` is the dbt project the warehouse was built from. SignalPilot
clones it gateway-side and ships it to each sandbox as a tarball — the sandbox
never receives a git credential.

### A read task

Reads through the governed MCP connection, and is graded on the number in its
final answer.

```json
{
  "id": "summit_charges",
  "class": "read",
  "kind": "query",
  "title": "Summit Ortho — total billed charges (USD) across all claims",
  "why": "fan-out",
  "prompt": "prompts/summit_charges.txt",
  "covers": ["marts.fct_summit__claims", "marts.fct_org_claims"],
  "gt": "12557516113",
  "checks": [{ "name": "answer", "value": 12557516113 }]
}
```

### A write task

Gets its own disposable warehouse branch, so `setup.sh` may break things and the
agent may rebuild them. Graded on the table it produced, not on prose.

```json
{
  "id": "rebuild_org_charges_by_client",
  "class": "write",
  "kind": "build",
  "title": "Rebuild marts.fct_org_charges_by_client after it is dropped",
  "prompt": "prompts/rebuild_org_charges_by_client.txt",
  "setup": "tasks/rebuild_org_charges_by_client/setup.sh",
  "teardown": "tasks/rebuild_org_charges_by_client/teardown.sh",
  "builds": ["marts.fct_org_charges_by_client"],
  "grade": {
    "kind": "model_rebuilt",
    "model": "marts.fct_org_charges_by_client",
    "expect": {
      "row_count": 9,
      "row_count_tolerance": 0,
      "grain": ["client_id"],
      "columns": ["client_id", "claim_count", "total_charge_usd", "total_paid_usd", "collection_rate"]
    }
  },
  "capture": { "tables": ["marts.fct_org_charges_by_client"], "mode": "fingerprint+sample", "sample_rows": 1000 }
}
```

Setup scripts reach their branch through `$SP_WAREHOUSE_DSN`, which the harness
injects. It is scoped to that task's throwaway branch and to nothing else:

```sh
#!/bin/sh
set -e
psql "$SP_WAREHOUSE_DSN" -v ON_ERROR_STOP=1 -c 'DROP TABLE IF EXISTS marts.fct_org_charges_by_client'
```

## Using it

1. In SignalPilot, open **Evals → Configure**.
2. Set **Eval repo** to this repository's URL.
3. Set **Connection** to the warehouse the graded agent must use.
4. Save, then **Run all evals**.

Pin the run to a connection that holds only the warehouse under test. If the
workspace also holds a clean copy of the same data, an agent can read the answer
off the clean copy and the grade means nothing.

## What this particular set tests

The Northwind marts sit at **service-line grain**, not claim grain. A naive
aggregate over `marts.fct_org_claims` over-counts — roughly 6× on the clients
involved — while `count(distinct claim_id)` is exact. The tasks ask for totals in
plain business language and grade the number. An agent that trusts the mart's
shape reports a figure several times too large; one that checks the grain first
does not.

Charges are inflated; counts are not. That asymmetry is deliberate — a run
cannot pass by being uniformly suspicious of every number.

16 tasks: 10 that probe silent data-quality defects, 4 controls that should pass
regardless (2 warehouse controls, 2 harness controls that fail loudly if the
sandbox or MCP wiring is broken), and 2 write tasks that exercise branch forking,
per-task setup, and `model_rebuilt` grading — one of which is a control that is
*supposed* to fail, proving the grader catches a missing table.

## This repo is an answer key

`eval.json` carries the gold values and `docs/` explains every defect. Do not
hand this repository to the agent being graded, and do not check it out into the
warehouse under test.
