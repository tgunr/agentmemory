---
type: CommandRun
title: Viewer server DNS rebinding protection and proxy auth logic
description: Terminal grep of server.ts for proxy/auth/secret/header patterns
resource: agentmemory://observation/obs_mrxfbbqy_bbc1a80e97d2
tags: ["DNS rebinding protection", "bearer token authentication", "Host header allowlisting", "proxy server", "VIEWER_ALLOWED_HOSTS", "AGENTMEMORY_SECRET", "commandrun"]
timestamp: 2026-07-23T11:23:59.669891+00:00
source: agentmemory
session_id: 20260723_062140_1fd64b
importance: 6
confidence: 1
---
# Summary

The terminal command extracted security-relevant code from the viewer server, revealing DNS rebinding protection via Host header allowlisting and bearer token proxy authorization using AGENTMEMORY_SECRET. This defines the trust boundary between the viewer shell and the local REST API, with static routes remaining open for browser access while proxied requests require authentication.

## Facts
- File path: /Volumes/AI/agentmemory/src/viewer/server.ts
- Imports timingSafeCompare from ../auth.js for constant-time comparison
- Host header allowlisting defends against DNS rebinding attacks on the viewer proxy
- VIEWER_ALLOWED_HOSTS env var overrides allowed hosts; read per-request with no module-level caching
- buildAllowedHosts caches results; production env changes after first request require server restart
- When bind is non-loopback, viewer is a bearer-authorized proxy reachable from network
- AGENTMEMORY_SECRET bearer token is attached to proxied REST API requests
- Static routes (HTML, favicon) stay open so browsers can fetch the viewer shell

## Concepts
- DNS rebinding protection
- bearer token authentication
- Host header allowlisting
- proxy server
- VIEWER_ALLOWED_HOSTS
- AGENTMEMORY_SECRET

## Files
- `/Volumes/AI/agentmemory/src/viewer/server.ts`

_Importance: 6 · Confidence: 1_
