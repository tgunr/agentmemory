---
type: FileRead
title: Read agentmemory API trigger routes and handlers
description: Lines 980-1059 of src/triggers/api.ts show HTTP API registration and auth-gated handlers
resource: agentmemory://observation/obs_mwutq6cg_fc507b09a66c
tags: ["HTTP API routing", "trigger registration", "auth middleware", "compression pipeline", "replay sessions", "KV session storage", "fileread"]
timestamp: 2026-11-24T15:02:40.288807+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 3
confidence: 1
---
# Summary

The read exposed backend HTTP API wiring in agentmemory's trigger module. It shows auth checks, request validation, and SDK trigger calls that delegate compression and replay operations to separate mem:: functions.

## Facts
- Read /Users/davec/MCP_Local/agentmemory/src/triggers/api.ts with limit 80 starting at offset 980; output covered lines 980-1059 and was truncated, with a hint to use offset=1060.
- The file registers HTTP triggers: POST /agentmemory/search with middleware function middleware::api-auth, GET /agentmemory/compression, POST /agentmemory/compression/retry, POST /agentmemory/compress-file, and GET /agentmemory/replay/load.
- api::compress-file requires auth via checkAuth(req, secret), requires a non-empty body.filePath or returns 400, then calls sdk.trigger with function_id mem::compress-file and payload containing filePath, returning 200 with the result.
- api::replay::load requires auth and a non-empty sessionId query parameter or returns 400, then calls sdk.trigger with function_id mem::replay::load and payload containing sessionId.
- api::replay::sessions requires auth, lists Session records from KV.sessions, sorts them by startedAt descending, and returns status 200 with { success: true, sessions }.
- The file has total_lines 4332 and file_size 170240 in the read result.

## Concepts
- HTTP API routing
- trigger registration
- auth middleware
- compression pipeline
- replay sessions
- KV session storage

## Files
- `/Users/davec/MCP_Local/agentmemory/src/triggers/api.ts`

_Importance: 3 · Confidence: 1_
