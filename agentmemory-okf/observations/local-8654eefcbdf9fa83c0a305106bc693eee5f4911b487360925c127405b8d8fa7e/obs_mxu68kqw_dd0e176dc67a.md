---
type: Search
title: Search bundled index.mjs for viewer server listen logic
description: Investigating how agentmemory viewer binds its HTTP port
resource: agentmemory://observation/obs_mxu68kqw_dd0e176dc67a
tags: ["HTTP server port binding", "viewer proxy", "agentmemory bundled distribution", "search"]
timestamp: 2026-12-19T08:44:50.312543+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 4
confidence: 1
---
# Summary

A bundled agentmemory distribution file was searched to locate where the viewer HTTP server binds its port. The code uses a tryListen retry mechanism calling server.listen(currentPort, host), and includes a proxy handler forwarding to an upstream REST port with 502 error handling. This supports debugging port binding/viewer proxy behavior.

## Facts
- File inspected: /opt/mcp/agentmemory/dist/index.mjs
- Pattern counts: createServer=2, viewer=87, 3113=3, listen(=1
- The single listen( call is server.listen(currentPort, host) inside a tryListen arrow function
- Viewer includes a proxy path handling resolvedRestPort, pathname, qs, method, req, res, secret with 502 "upstream error" on failure
- Listening logic uses currentPort starting from requestedPort with retry via attempt counter

## Concepts
- HTTP server port binding
- viewer proxy
- agentmemory bundled distribution

## Files
- `/opt/mcp/agentmemory/dist/index.mjs`

_Importance: 4 · Confidence: 1_
