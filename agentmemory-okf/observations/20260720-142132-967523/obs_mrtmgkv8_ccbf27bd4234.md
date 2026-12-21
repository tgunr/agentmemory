---
type: CommandRun
title: Viewer token bootstrap found in server.ts grep
description: Searched server.ts and document.ts for sessionStorage, VIEWER_TOKEN, token, Authorization, bearer, secret patterns
resource: agentmemory://observation/obs_mrtmgkv8_ccbf27bd4234
tags: ["bearer token authentication", "AGENTMEMORY_SECRET", "timingSafeCompare", "viewer proxy", "commandrun"]
timestamp: 2026-07-20T19:32:57.376914+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 5
confidence: 1
---
# Summary

A grep of src/viewer/server.ts and src/viewer/document.ts revealed the viewer's bearer-token authentication mechanism. The AGENTMEMORY_SECRET is used both to validate inbound bearer tokens (via timingSafeCompare) and to authenticate outbound proxy calls to the REST API as a Bearer token. A non-loopback bind requires the secret to be configured, otherwise the server exits with an error directing operators to unset AGENTMEMORY_VIEWER_HOST or set AGENTMEMORY_SECRET.

## Facts
- src/viewer/server.ts line 49 references AGENTMEMORY_SECRET as a bearer token for proxying to the local REST API
- src/viewer/server.ts line 129 uses timingSafeCompare(match[1], secret) for constant-time secret comparison
- src/viewer/server.ts lines 221-228 require AGENTMEMORY_SECRET to be set when AGENTMEMORY_VIEWER_HOST is non-loopback, otherwise the viewer refuses to start
- src/viewer/server.ts line 236 stores the provided secret as inboundSecret
- src/viewer/server.ts line 322 passes secret to proxyToRestApi for upstream calls
- src/viewer/server.ts lines 428-429 set the outbound header Authorization: Bearer ${secret}
- src/viewer/document.ts returned no matches for the searched patterns

## Concepts
- bearer token authentication
- AGENTMEMORY_SECRET
- timingSafeCompare
- viewer proxy

## Files
- `src/viewer/server.ts`
- `src/viewer/document.ts`

_Importance: 5 · Confidence: 1_
