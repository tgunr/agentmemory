---
type: CommandRun
title: AgentMemory export returns HTTP 413 payload too large
description: execute_code via hermes_tools terminal, ~25.9 s duration
resource: agentmemory://observation/obs_mxvy6jvw_9319631ec616
tags: ["HTTP 413 Payload Too Large", "API response size limit", "AgentMemory export pagination", "Bearer token authentication", "commandrun"]
timestamp: 2026-12-20T14:34:51.308444+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 5
confidence: 1
---
# Summary

The agent exported AgentMemory data via an authenticated curl request to a local endpoint. The server returned HTTP 413 because the approximately 60 MiB payload exceeded the engine transport message limit, stopping at "graphEd". The error body recommends paging or narrowing the export, which is relevant for designing large-result handling.

## Facts
- Tool execute_code ran Python through hermes_tools.terminal; exit_code 0, status ok, is_error false
- Code reads AGENTMEMORY_SECRET from ~/.agentmemory/.env and calls curl with Bearer auth
- Request: GET http://10.1.2.1:3111/agentmemory/export?maxSessions=1&offset=0
- Response: HTTP 413, 321 bytes, 25.43 s; body saved to /tmp/pve_exp_test.json
- Error: response is 60.0 MiB over the ~60 MiB engine transport message limit; limitBytes 62914560; oversized true; stoppedAt "graphEd"
- Error suggests narrowing with maxSessions/offset, paging with collectionLimit/collectionOffset, or subset with collections=
- 3 terminal calls made; kernel session reused, execution_count 93

## Concepts
- HTTP 413 Payload Too Large
- API response size limit
- AgentMemory export pagination
- Bearer token authentication

## Files
- `/tmp/pve_exp_test.json`
- `~/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
