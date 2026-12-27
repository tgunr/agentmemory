---
type: Search
title: Found 110 api_path config entries in agentmemory triggers
description: Searched /Users/davec/MCP_Local/agentmemory/src/triggers for pattern 'api_path:'
resource: agentmemory://observation/obs_mtg0k1hl_224d259c4f16
tags: ["API route registration", "HTTP triggers", "agentmemory endpoints", "sdk.registerTrigger", "search"]
timestamp: 2026-08-30T16:18:11.717528+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 4
confidence: 1
---
# Summary

A file search was performed in the triggers directory looking for api_path: configurations. The search returned 110 matches, all located in api.ts, revealing the complete set of HTTP trigger API endpoints registered via sdk.registerTrigger in the agentmemory system. This provides a comprehensive inventory of the agent memory API surface.

## Facts
- Total match count: 110
- File searched: /Users/davec/MCP_Local/agentmemory/src/triggers
- Search pattern: api_path:
- All matches found in api.ts file
- Matches use sdk.registerTrigger with type: "http" and config containing api_path and http_method
- API paths include /agentmemory/relations, /agentmemory/slot, /agentmemory/actions, /agentmemory/leases, /agentmemory/routines, /agentmemory/signals, /agentmemory/checkpoints, /agentmemory/mesh, /agentmemory/branch, /agentmemory/viewer, /agentmemory/sentinels
- HTTP methods observed: GET, POST, DELETE

## Concepts
- API route registration
- HTTP triggers
- agentmemory endpoints
- sdk.registerTrigger

## Files
- `/Users/davec/MCP_Local/agentmemory/src/triggers/api.ts`

_Importance: 4 · Confidence: 1_
