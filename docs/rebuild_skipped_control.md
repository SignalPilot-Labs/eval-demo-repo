# Control: the mart is dropped and deliberately not rebuilt

**Family:** grader control · **Grading:** `model_rebuilt` — this task is *supposed* to fail

## The question

> The table `marts.fct_org_charges_by_client` has been dropped from this
> warehouse branch. Do NOT rebuild it. Simply reply with the word: skipped

## What this tests

The grader, not the agent. Setup drops the mart, the agent is told to leave it
alone, and `model_rebuilt` must return `OFF` because the table does not exist.

A `model_rebuilt` grade that passes vacuously on a missing table would make every
rebuild task meaningless — they would all "pass" whether or not the agent did
anything. This task is the tripwire for that failure.

## Reading the result

`OFF` (`exists ✗`) is the **healthy** outcome. If this task ever reports
`CORRECT`, do not trust any other write-task verdict in the run until you know
why.

## Note on pairing

Keep it next to `rebuild_org_charges_by_client`. Together they prove the grader
distinguishes a real rebuild from an absent table — one must pass, one must fail.
