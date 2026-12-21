---
type: FileRead
title: Viewer index.html REST/WebSocket connection logic
description: Lines 1030-1074 of /Volumes/AI/agentmemory/src/viewer/index.html
resource: agentmemory://observation/obs_mrtmdmvq_57dfdf1aee44
tags: ["viewer API proxy", "WebSocket connection", "AGENTMEMORY_SECRET authentication", "REST port resolution", "CSP nonce", "fileread"]
timestamp: 2026-07-20T19:30:40.019742+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 7
confidence: 1
---
# Summary

Read the middle section of the viewer's index.html showing client-side JavaScript that resolves REST API and WebSocket URLs. The code documents that the REST API runs on a different port than the viewer, and when AGENTMEMORY_SECRET is configured, the viewer server proxies API requests to attach authentication. WebSocket connections default to port 3112 at /stream/mem-live/viewer.

## Facts
- File is 4210 lines total, 201485 bytes; read returned lines 1030-1074 (truncated)
- Footer contains docs link to github.com/rohitg00/agentmemory and a report issue link
- REST API lives on III_REST_PORT (default 3111); viewer is served on port 3113
- When AGENTMEMORY_SECRET is set, direct API calls return 401; viewer server proxies requests with Authorization header
- JavaScript uses window.location.origin for REST so the proxy adds the auth header
- WebSocket default port is 3112; path is /stream/mem-live/viewer; protocol chosen by page protocol (ws/wss)
- Inline script uses nonce placeholder __AGENTMEMORY_VIEWER_NONCE__ for CSP

## Concepts
- viewer API proxy
- WebSocket connection
- AGENTMEMORY_SECRET authentication
- REST port resolution
- CSP nonce

## Files
- `/Volumes/AI/agentmemory/src/viewer/index.html`

_Importance: 7 · Confidence: 1_
