---
type: FileRead
title: Viewer server source extracted from agentmemory bundle
description: Read around tryListen in /opt/mcp/agentmemory/dist/index.mjs
resource: agentmemory://observation/obs_mxu68t5z_0eafff805be0
tags: ["viewer server", "REST proxy", "inbound bearer auth", "tryListen port retry", "fileread"]
timestamp: 2026-12-19T08:45:01.223183+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 4
confidence: 1
---
# Summary

A terminal command extracted the viewer HTTP server section of the bundled agentmemory index.mjs, revealing routing, CORS, inbound bearer auth, REST proxying, and the port-binding retry logic around tryListen.

## Facts
- File inspected: /opt/mcp/agentmemory/dist/index.mjs
- Viewer server handles OPTIONS with CORS preflight (204, Access-Control-Max-Age 86400)
- GET routes: "/", "/viewer", "/agentmemory/viewer" render viewer document with CSP; "/favicon.svg" serves VIEWER_FAVICON
- Inbound secret enforced via requireInboundBearer on Authorization header; returns 401 "unauthorized" on failure
- Other requests proxied via proxyToRestApi(resolvedRestPort, pathname, qs, method, req, res, secret); errors logged and 502 returned
- tryListen uses server.listen(currentPort, host) with server.on("listening", ...) callback; retry logic via attempt/currentPort variables

## Concepts
- viewer server
- REST proxy
- inbound bearer auth
- tryListen port retry

## Files
- `/opt/mcp/agentmemory/dist/index.mjs`

_Importance: 4 · Confidence: 1_
