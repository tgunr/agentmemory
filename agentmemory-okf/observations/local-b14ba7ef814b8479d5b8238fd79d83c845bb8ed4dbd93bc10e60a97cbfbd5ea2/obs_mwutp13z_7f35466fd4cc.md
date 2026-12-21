---
type: FileRead
title: Read viewer server.ts lines 240-332
description: read_file on /Users/davec/MCP_Local/agentmemory/src/viewer/server.ts with offset 240, limit 120
resource: agentmemory://observation/obs_mwutp13z_7f35466fd4cc
tags: ["HTTP server middleware", "CORS host/origin allowlisting", "bearer token authentication", "lazy port resolution", "fileread"]
timestamp: 2026-11-24T15:01:46.847012+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 5
confidence: 1
---
# Summary

Read a slice of the viewer HTTP server implementation showing middleware for CORS host/origin allowlisting, request guard validation, route handling for the viewer UI and favicon, and optional bearer token authentication. The port is resolved lazily from the bound server address to support OS-assigned ports and EADDRINUSE retries.

## Facts
- Tool read_file returned status ok, duration 8ms, no error
- File path: /Users/davec/MCP_Local/agentmemory/src/viewer/server.ts
- Code shown covers lazy port resolution using server.address().port fallback
- CORS allowlists (allowedHosts, allowedOrigins) built once via buildAllowedHosts/buildAllowedOrigins with actual port
- Request handler checks host allowance via isHostAllowed, returns 403 forbidden host if rejected
- checkRequestGuard validates method/headers/origins, returns JSON error on rejection
- GET /, /viewer, /agentmemory/viewer routes render viewer HTML with CSP and no-cache headers
- GET /favicon.svg serves VIEWER_FAVICON SVG with 1-hour cache
- Bearer token auth enforced when inboundSecret is non-null via requireInboundBearer

## Concepts
- HTTP server middleware
- CORS host/origin allowlisting
- bearer token authentication
- lazy port resolution

## Files
- `/Users/davec/MCP_Local/agentmemory/src/viewer/server.ts`

_Importance: 5 · Confidence: 1_
