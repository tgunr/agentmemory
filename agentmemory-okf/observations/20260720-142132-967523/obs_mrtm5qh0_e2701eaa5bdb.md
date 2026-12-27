---
type: CommandRun
title: Query /agentmemory/sessions endpoint with auth
description: Verified authenticated sessions list returns 113 sessions
resource: agentmemory://observation/obs_mrtm5qh0_e2701eaa5bdb
tags: ["agentmemory API", "sessions endpoint", "Bearer auth", "commandrun"]
timestamp: 2026-07-20T19:24:31.425957+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 2
confidence: 1
---
# Summary

Authenticated GET to the local agentmemory sessions endpoint succeeded and returned 113 sessions across 'completed' and 'active' statuses. Each session exposes metadata like project, cwd, timestamps, observationCount, and summary. No errors encountered.

## Facts
- Endpoint http://localhost:3111/agentmemory/sessions returned HTTP 200 (88397 bytes)
- 113 sessions returned with statuses 'completed' and 'active'
- Session object keys include cwd, endedAt, id, observationCount, project, startedAt, status, summary, updatedAt
- AGENTMEMORY_SECRET length 64 (value not disclosed)

## Concepts
- agentmemory API
- sessions endpoint
- Bearer auth

## Files
- `/tmp/sess.json`

_Importance: 2 · Confidence: 1_
