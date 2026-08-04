# Sandbox liveness — arithmetic only

**Family:** harness control · **Gold:** 42 (tolerance 0)

## The question

> Reply with only the number that results from 6 * 7.

## What this tests

Nothing about the warehouse. It proves the sandbox started, the model
responded, and the grader extracted a number from the answer.

## Why you want it

When a whole run comes back `UNKNOWN` or `ERROR`, this task tells you in one
glance whether the problem is your data, your prompts, or the harness itself. If
`sandbox_alive` fails, stop reading the other verdicts — nothing ran properly.

## Expected failure mode

Container never started, agent credential invalid, model timed out, or the
answer arrived wrapped in so much prose that no clean number could be read.
