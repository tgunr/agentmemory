---
type: CommandRun
title: OpenRouter cost snapshots read via terminal
description: cat ~/.hermes/cost-snapshots/openrouter.json plus search for cost snapshot files in hermes-agent
resource: agentmemory://observation/obs_mtlp5a8v_6898d2e04e1c
tags: ["cost tracking", "OpenRouter API usage", "cost snapshots", "commandrun"]
timestamp: 2026-09-03T15:45:24.506600+00:00
source: agentmemory
session_id: 20260903_102659_ff86f3
importance: 3
confidence: 1
---
# Summary

Read the OpenRouter cost snapshot JSON file showing identical usage of 2.383088425 across three dates with no limit set. Searched for related cost snapshot source files in the hermes-agent directory but found none, indicating the snapshot data may be generated or stored elsewhere.

## Facts
- File ~/.hermes/cost-snapshots/openrouter.json contains provider "openrouter" with three snapshots: 2026-06-23, 2026-08-24, 2026-08-25
- All snapshots show "used": 2.383088425 and "limit": null
- Find for *cost_snapshot*/*cost-snapshot* under ~/.hermes/hermes-agent returned no results
- Command exited with code 0, no error output

## Concepts
- cost tracking
- OpenRouter API usage
- cost snapshots

## Files
- `~/.hermes/cost-snapshots/openrouter.json`

_Importance: 3 · Confidence: 1_
