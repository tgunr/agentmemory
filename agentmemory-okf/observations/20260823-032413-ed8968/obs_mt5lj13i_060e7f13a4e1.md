---
type: file_edit
title: Export endpoint pagination reads from request body with query fallback
description: /Users/davec/MCP_Local/agentmemory/src/triggers/api.ts
resource: agentmemory://observation/obs_mt5lj13i_060e7f13a4e1
tags: ["pagination", "POST endpoint body parsing", "export chunking", "iii engine", "file_edit"]
timestamp: 2026-08-23T09:19:48.555967+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 6
confidence: 1
---
# Summary

The /export endpoint previously hardcoded an empty payload, causing timeouts on large corpora. Pagination was then wired through query params only, but since the endpoint is POST-based and GET-with-query 404s on this iii build, callers couldn't pass pagination. The edit reads maxSessions/offset from the request body (accepting both numbers and strings) with query_params fallback, enabling chunked exports.

## Facts
- Modified the /export route handler in src/triggers/api.ts around line 1363
- Previously read maxSessions/offset only from req.query_params as strings
- Now reads from request body first (supporting number and string types), falling back to query_params for compatibility
- HTTP endpoint is POST; GET-with-query 404s on this iii build, so body-based pagination is needed
- Validation requires integers: maxSessions > 0, offset >= 0

## Concepts
- pagination
- POST endpoint body parsing
- export chunking
- iii engine

## Files
- `/Users/davec/MCP_Local/agentmemory/src/triggers/api.ts`

_Importance: 6 · Confidence: 1_
