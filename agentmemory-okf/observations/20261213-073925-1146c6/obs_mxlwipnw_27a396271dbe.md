---
type: CommandRun
title: Inspected agentmemory dist bundle for export route and build age
description: Debugging whether agentmemory export route exists in dist/index.mjs and whether build predates running worker
resource: agentmemory://observation/obs_mxlwipnw_27a396271dbe
tags: ["agentmemory MCP server", "dist build bundle inspection", "route registration", "stale build check", "commandrun"]
timestamp: 2026-12-13T13:50:37.676422+00:00
source: agentmemory
session_id: 20261213_073925_1146c6
importance: 5
confidence: 1
---
# Summary

A diagnostic command checked the compiled agentmemory bundle for an export route registration and compared build timestamp against the running worker process. No export route string was found in dist/index.mjs, and the bundle is significantly older than the process start, pointing to a stale build or missing route implementation that needs investigation.

## Facts
- Grep for "agentmemory/export" pattern in dist/index.mjs returned no matches (empty output), suggesting the export route is not registered in the built bundle
- dist/index.mjs mtime is Nov 23 14:36, size 1,212,682 bytes, executable
- Worker process PID 30473 started Sun Dec 13 07:47:32 2026, so the bundle predates the process start by ~20 days
- package.json version is 0.9.33

## Concepts
- agentmemory MCP server
- dist build bundle inspection
- route registration
- stale build check

## Files
- `/Users/davec/MCP_Local/agentmemory/dist/index.mjs`
- `/Users/davec/MCP_Local/agentmemory/package.json`

_Importance: 5 · Confidence: 1_
