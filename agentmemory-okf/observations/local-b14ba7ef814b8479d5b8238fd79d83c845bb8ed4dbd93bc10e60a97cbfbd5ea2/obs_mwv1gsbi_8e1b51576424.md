---
type: CommandRun
title: Run memory compression CLI
description: Executing agent memory compression via node dist/cli.mjs
resource: agentmemory://observation/obs_mwv1gsbi_8e1b51576424
tags: ["memory compression", "CLI tool", "observation recovery", "commandrun"]
timestamp: 2026-11-24T18:39:19.134029+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 5
confidence: 1
---
# Summary

The system executed a memory compression task on the project located at /Users/davec/.hermes. It scanned existing observations and sessions to compress the agent's memory state, successfully recovering 4 items.

## Facts
- Command: node dist/cli.mjs compression --project /Users/davec/.hermes --retry --limit 50 --json
- Scanned 143 observations and 2 sessions
- Recovered 4 observations
- Operation completed successfully with exit code 0

## Concepts
- memory compression
- CLI tool
- observation recovery

## Files
- `/Users/davec/MCP_Local/agentmemory/dist/cli.mjs`
- `/Users/davec/.hermes`

_Importance: 5 · Confidence: 1_
