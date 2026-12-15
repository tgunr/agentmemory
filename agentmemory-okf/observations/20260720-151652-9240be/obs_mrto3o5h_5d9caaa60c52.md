---
type: CommandRun
title: Inspect agent memory endpoints
description: Querying various memory storage categories via local API
resource: agentmemory://observation/obs_mrto3o5h_5d9caaa60c52
tags: ["agent memory", "semantic memory", "procedural memory", "uv-printing", "commandrun"]
timestamp: 2026-07-20T20:18:54.338663+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 3
confidence: 1
---
# Summary

The agent executed a shell loop to poll multiple memory sub-endpoints via curl. This was done to assess the current state of the agent's long-term memory and context retention.

## Facts
- Endpoint base URL is http://localhost:3113/agentmemory/
- Found one memory entry: "Love State test memory - white oak UV p" with concepts ["uv-printing", "white-oak", "test"]
- Found one session: ID cb731076e754, ended at 2026-07-20T15:08:27.279Z in /Users/davec/.hermes/hermes-agent
- Most other memory categories (lessons, crystals, actions, semantic, procedural, insights) are currently empty

## Concepts
- agent memory
- semantic memory
- procedural memory
- uv-printing

## Files
- `/Users/davec/.hermes/hermes-agent`

_Importance: 3 · Confidence: 1_
