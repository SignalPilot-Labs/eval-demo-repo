# Gateway reachable over MCP

**Family:** harness control · **Gold:** 1 (tolerance 0)

## The question

> Use the SignalPilot MCP tools to list the database connections available to
> you. Reply with only `1` if the call succeeded, or `0` if it failed.

## What this tests

Egress from the sandbox to the gateway, the per-task API key, and the MCP tool
wiring — without asserting anything about warehouse contents. An empty list still
counts as success: the point is that the call worked.

## Why you want it

It separates "the agent got the data wrong" from "the agent never had data".
Paired with `sandbox_alive`, it localises a broken run to one of three layers:
sandbox, gateway connectivity, or the warehouse itself.

## Expected failure mode

Network policy blocking egress, wrong `SP_EVAL_MCP_URL`, an expired or unbound
task key, or a connection pin that does not exist in the workspace.
