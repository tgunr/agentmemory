---
type: FileRead
title: Read actions.ts implementing memory action creation and update functions
description: Tool read_file for /Volumes/AI/agentmemory/src/functions/actions.ts; output truncated before the rest of mem::action-update.
resource: agentmemory://observation/obs_mrto1hb6_1153c0c0fe89
tags: ["action lifecycle", "dependency edges", "keyed mutex", "audit logging", "TypeScript SDK functions", "fileread"]
timestamp: 2026-07-20T20:17:12.157183+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 3
confidence: 1
---
# Summary

The agent read the action module to understand how memory actions and their dependency edges are created and audited. The observed implementation shows validation, parent checks, edge validation, blocking behavior for requires edges, and transactional-style persistence under a keyed lock. The result is incomplete because the tool output truncates the remaining action-update logic.

## Facts
- The file defines registerActionsFunction(sdk: ISdk, kv: StateKV) and registers functions for memory actions using the iii-sdk.
- mem::action-create accepts title required plus optional description, priority, createdBy, project, tags, parentId, sourceObservationIds, sourceMemoryIds, and edges of type and targetActionId.
- It returns success false with error title is required when title is missing or not a string, and it trims title and description.
- Created actions get an id from generateId act, status pending, priority clamped to 1 through 10 with default 5, timestamps, and createdBy default unknown; a parent action must exist if parentId is supplied.
- Valid edge types are requires, unlocks, spawned_by, gated_by, and conflicts_with; each target action must exist, and edges are stored as ActionEdge records with ids from generateId ae.
- If any requires edge is present the new action status becomes blocked before persistence; the action is written to KV.actions, audited as action_create with actor and edges, then edges are written to KV.actionEdges, all inside withKeyedLock mem:actions.
- The read output is truncated after the beginning of mem::action-update, which includes fields actionId, status, title, and description.

## Concepts
- action lifecycle
- dependency edges
- keyed mutex
- audit logging
- TypeScript SDK functions

## Files
- `/Volumes/AI/agentmemory/src/functions/actions.ts`

_Importance: 3 · Confidence: 1_
