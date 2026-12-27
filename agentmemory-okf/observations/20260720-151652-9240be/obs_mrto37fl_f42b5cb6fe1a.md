---
type: CommandRun
title: Query agentmemory sessions and state_store contents
description: Inspected localhost:3113 sessions/diagnostics and /Users/davec/data/agentmemory/data/state_store.db
resource: agentmemory://observation/obs_mrto37fl_f42b5cb6fe1a
tags: ["agentmemory", "sessions API", "state store", "post_tool_call", "commandrun"]
timestamp: 2026-07-20T20:18:32.669730+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 3
confidence: 1
---
# Summary

Queried the local agentmemory service and found one completed session that contained only system hook triggers with no actionable tool execution data. The state store directory holds SQLite files and numerous binary memory/index/observation blobs. No diagnostics were returned.

## Facts
- Sessions endpoint returned one completed session id cb731076e754 for project /Users/davec/.hermes/hermes-agent with 4 observations
- Session started 2026-07-16T14:32:20.983Z and ended 2026-07-20T15:08:27.279Z
- Session summary concepts: system hooks, post_tool_call, missing telemetry; no technical decisions made because no actionable tool data was received
- Diagnostics endpoint returned empty response
- state_store.db is a directory containing kv.sqlite and state.db plus many mem:* .bin files (memories, graph, index, obs, metrics, etc.)

## Concepts
- agentmemory
- sessions API
- state store
- post_tool_call

## Files
- `/Users/davec/data/agentmemory/data/state_store.db`

_Importance: 3 · Confidence: 1_
