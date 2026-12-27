---
type: FileRead
title: Read api.ts showing commits and sessions HTTP endpoints
description: Lines 820-879 of 3234 in /Volumes/AI/agentmemory/src/triggers/api.ts
resource: agentmemory://observation/obs_mrtm4yui_9f73bd1a12e9
tags: ["HTTP trigger registration", "Key-value storage (kv.list, kv.get)", "API authentication middleware", "Query parameter filtering and pagination", "agent scope isolation", "fileread"]
timestamp: 2026-07-20T19:23:55.621116+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 5
confidence: 1
---
# Summary

Read a section of the API triggers file revealing two registered HTTP endpoints for commits and sessions. The commits endpoint uses explicit middleware auth and KV-based filtering with pagination, while the sessions endpoint performs inline auth, agent-scoped filtering, and per-session summary enrichment. The file is large and truncated, indicating more endpoints follow at higher offsets.

## Facts
- File path: /Volumes/AI/agentmemory/src/triggers/api.ts, 3234 total lines, 123487 bytes
- Read offset 820 with limit 60, showing lines 820-879, truncated with hint to use offset=880
- GET /agentmemory/commits (api::commits) checks auth, filters CommitLink from KV.commits by optional branch/repo query params, sorts by linkedAt descending, clamps limit to 1-500 (default 100)
- Commits endpoint registered with middleware_function_ids: ["middleware::api-auth"]
- GET /agentmemory/sessions (api::sessions) checks auth directly, lists Session from KV.sessions, filters by agentId (supports "*" wildcard and agent scope isolation), fetches SessionSummary via kv.get per session and merges results
- Both endpoints use checkAuth(req, secret) for authentication

## Concepts
- HTTP trigger registration
- Key-value storage (kv.list, kv.get)
- API authentication middleware
- Query parameter filtering and pagination
- agent scope isolation

## Files
- `/Volumes/AI/agentmemory/src/triggers/api.ts`

_Importance: 5 · Confidence: 1_
