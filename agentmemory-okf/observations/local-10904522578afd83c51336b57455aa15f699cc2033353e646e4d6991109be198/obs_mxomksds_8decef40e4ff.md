---
type: CommandRun
title: Inspect Agent Memory State Store
description: Analyzing session, memory, and graph node statistics
resource: agentmemory://observation/obs_mxomksds_8decef40e4ff
tags: ["state store", "data integrity audit", "graph nodes", "session management", "commandrun"]
timestamp: 2026-12-15T11:35:36.880064+00:00
source: agentmemory
session_id: local-10904522578afd83c51336b57455aa15f699cc2033353e646e4d6991109be198
importance: 5
confidence: 1
---
# Summary

Executed a Python script to audit the integrity and scale of the agent's local state store. The script parsed binary-encoded JSON files for sessions, memories, and graph nodes to verify data consistency.

## Facts
- Found 10,492 sessions
- Found 7,778 memories
- Found 33,976 graph nodes
- Observed 63,635 total observations across sessions
- 52 session files are missing or failed to load
- Session metadata keys include: cwd, endedAt, id, observationCount, project, startedAt, status, updatedAt

## Concepts
- state store
- data integrity audit
- graph nodes
- session management

## Files
- `~/data/agentmemory/data/state_store.db`

_Importance: 5 · Confidence: 1_
