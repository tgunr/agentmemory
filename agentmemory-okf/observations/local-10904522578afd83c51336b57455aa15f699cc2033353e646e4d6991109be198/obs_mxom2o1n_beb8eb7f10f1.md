---
type: Search
title: Search for pagination and payload size constraints
description: Investigating oversized payload handling and export limits in agentmemory
resource: agentmemory://observation/obs_mxom2o1n_beb8eb7f10f1
tags: ["pagination", "payload size limits", "HTTP 413 Payload Too Large", "query parameter filtering", "search"]
timestamp: 2026-12-15T11:21:31.451060+00:00
source: agentmemory
session_id: local-10904522578afd83c51336b57455aa15f699cc2033353e646e4d6991109be198
importance: 5
confidence: 1
---
# Summary

The user searched for occurrences of "oversized", "collectionLimit", and "maxSessions" to understand how the system handles large data exports and pagination. The results show that the API implements payload size checks and provides query parameters to mitigate oversized responses via pagination.

## Facts
- The `/agentmemory/export` route uses `maxSessions` and `collectionLimit` query parameters.
- Payload size is guarded by `checkPayloadFrameSize` from `../state/frame-guard.js`.
- Oversized payloads trigger a 413 status code with an `oversizedPayloadError` message.
- `src/mcp/tools-registry.ts` defines documentation for `maxSessions` and `collectionLimit` related to memory pagination.

## Concepts
- pagination
- payload size limits
- HTTP 413 Payload Too Large
- query parameter filtering

## Files
- `src/triggers/api.ts`
- `src/triggers/compression.ts`
- `src/mcp/tools-registry.ts`
- `src/mcp/standalone.ts`

_Importance: 5 · Confidence: 1_
