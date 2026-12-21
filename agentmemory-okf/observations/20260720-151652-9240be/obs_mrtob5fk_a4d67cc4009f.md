---
type: FileRead
title: Viewer server.ts proxy forwarding logic (lines 420-464)
description: Reading /Volumes/AI/agentmemory/src/viewer/server.ts, lines 420-464 of 473 (offset 420, limit 45)
resource: agentmemory://observation/obs_mrtob5fk_a4d67cc4009f
tags: ["Node.js HTTP proxy", "fetch with AbortController timeout", "CORS headers", "Bearer token authentication", "path prefix routing", "HTTP 504 gateway timeout", "fileread"]
timestamp: 2026-07-20T20:24:43.325316+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 3
confidence: 1
---
# Summary

The agent read a middle section of the viewer server.ts file, revealing a reverse-proxy implementation that forwards requests to a local upstream backend with path prefixing, Bearer auth, content-type passthrough, and a 10-second timeout producing a 504. This is part of understanding the viewer's proxy behavior in the agentmemory project; further reading from offset 465 is needed to see the remaining response-header and end-of-handler logic.

## Facts
- Lines 420-464 show a request proxy handler: it builds an upstream URL at http://127.0.0.1:${restPort}${upstreamPath}, prepending /agentmemory to the pathname when it does not already start with that prefix.
- Upstream request forwards optional Authorization header as Bearer ${secret} when secret is set, and copies Content-Type from the incoming request if present.
- Request body is read via readBody(req) only for POST, PUT, DELETE, and PATCH methods.
- Upstream fetch uses an AbortController with a 10000 ms (10s) timeout; an AbortError returns HTTP 504 JSON { error: "upstream timeout" }, other errors are rethrown.
- Response is read as text and headers include CORS headers from corsHeaders(req), merged with other response headers.
- File total is 473 lines, size 16494 bytes; the read was truncated and hinted at offset=465 to continue.

## Concepts
- Node.js HTTP proxy
- fetch with AbortController timeout
- CORS headers
- Bearer token authentication
- path prefix routing
- HTTP 504 gateway timeout

## Files
- `/Volumes/AI/agentmemory/src/viewer/server.ts`

_Importance: 3 · Confidence: 1_
