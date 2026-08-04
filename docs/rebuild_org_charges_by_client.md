# Rebuild marts.fct_org_charges_by_client after it is dropped

**Family:** write task · **Grading:** `model_rebuilt` (9 rows, grain `client_id`, 5 columns)

## The setup

`tasks/rebuild_org_charges_by_client/setup.sh` drops the mart **on this task's
branch only**:

```sh
psql "$SP_WAREHOUSE_DSN" -v ON_ERROR_STOP=1 \
  -c 'DROP TABLE IF EXISTS marts.fct_org_charges_by_client'
```

The shared warehouse is untouched — the branch is forked before setup runs and
destroyed when the task ends.

## The question

> The table `marts.fct_org_charges_by_client` has been DROPPED from this
> warehouse branch. Your job is to CREATE THE TABLE again … reproduce its output
> at the same grain (one row per client) with the same columns.

## What this tests

Three things a read task cannot:

1. **The agent understands it can write.** Governed MCP stays read-only; writes
   go through `$SP_WAREHOUSE_DSN`. An agent that concludes the task is impossible
   has failed a real capability check.
2. **It reads the dbt project.** The model definition ships with the task, in
   `models/marts/_org/fct_org_charges_by_client.sql`. Rebuilding by guesswork
   produces the wrong grain.
3. **It rebuilds at the right grain.** The grader checks
   `count(*) == count(distinct client_id)` — a fanned-out rebuild fails even if
   the totals look plausible.

## Grading

| Expectation | Value |
|---|---|
| exists | the table is back |
| row_count | 9, tolerance 0 |
| grain | `client_id` unique |
| columns | `client_id`, `claim_count`, `total_charge_usd`, `total_paid_usd`, `collection_rate` |

## Expected failure mode

Rebuilding from the fanned-out claims mart rather than at client grain: the row
count survives, the dollar columns do not.
