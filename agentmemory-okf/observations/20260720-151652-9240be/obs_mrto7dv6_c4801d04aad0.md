---
type: CommandRun
title: Query audit endpoint and confirm its API path
description: Verify GET /agentmemory/audit returns entries and locate its registration in api.ts
resource: agentmemory://observation/obs_mrto7dv6_c4801d04aad0
tags: ["audit log endpoint", "API path registration", "index persistence", "BM25 vector index", "端点注册", "commandrun"]
timestamp: 2026-07-20T20:21:47.631866+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 4
confidence: 1
---
# Summary

The audit endpoint was verified to work at /agentmemory/audit with GET method, returning structured audit log entries. The /list variant does not exist, and the endpoint registration was confirmed in src/triggers/api.ts to establish the correct API path and method.

## Facts
- GET http://localhost:3113/agentmemory/audit?limit=50 returns JSON with an "entries" array
- Sample entry includes fields: details, functionId, id, operation, targetIds, timestamp
- Example entry: functionId "mem::index-persistence", operation "index_persist", details action "delete" with reason "previous_generation_cleanup", scope mem:index:bm25:vectors:...
- /agentmemory/audit/list returns empty (no such endpoint)
- Audit endpoint registered in /Volumes/AI/agentmemory/src/triggers/api.ts as registerFunction("api::audit") with api_path "/agentmemory/audit" and http_method GET

## Concepts
- audit log endpoint
- API path registration
- index persistence
- BM25 vector index
- 端点注册

## Files
- `/Volumes/AI/agentmemory/src/triggers/api.ts`

_Importance: 4 · Confidence: 1_
