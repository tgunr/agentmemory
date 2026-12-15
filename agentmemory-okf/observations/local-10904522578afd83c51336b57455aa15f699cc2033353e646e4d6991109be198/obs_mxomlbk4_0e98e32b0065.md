---
type: CommandRun
title: Verify AgentMemory Data Consistency
description: Comparison of HTTP export vs local state store
resource: agentmemory://observation/obs_mxomlbk4_0e98e32b0065
tags: ["data consistency", "state store", "API validation", "agentmemory", "commandrun"]
timestamp: 2026-12-15T11:36:01.732686+00:00
source: agentmemory
session_id: local-10904522578afd83c51336b57455aa15f699cc2033353e646e4d6991109be198
importance: 5
confidence: 1
---
# Summary

The agent executed a complex verification script to ensure that the data served via the AgentMemory HTTP API matches the underlying local state store. The validation confirmed that sessions and observations are consistent between the API and the local database.

## Facts
- Used curl to fetch session data from http://127.0.0.1:3111/agentmemory/export
- Compared HTTP response against local binary files in ~/data/agentmemory/data/state_store.db
- Verified session equality, observation ID sets, and full object equality
- Result: ALL_EQUAL: True
- Page version: 0.9.33

## Concepts
- data consistency
- state store
- API validation
- agentmemory

## Files
- `~/.agentmemory/.env`
- `~/data/agentmemory/data/state_store.db`
- `/tmp/page5.json`

_Importance: 5 · Confidence: 1_
