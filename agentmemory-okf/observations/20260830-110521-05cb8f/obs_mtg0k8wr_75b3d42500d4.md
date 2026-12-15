---
type: Search
title: Search for memory function patterns
description: Searching for implementations of mem:: namespace functions
resource: agentmemory://observation/obs_mtg0k8wr_75b3d42500d4
tags: ["memory management", "agent-scope isolation", "mem:: namespace", "function registration", "search"]
timestamp: 2026-08-30T16:18:21.336581+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 5
confidence: 1
---
# Summary

The search identified several core functions belonging to the mem:: namespace. This reveals how memory operations like searching, exporting, and paging are implemented within the functions directory.

## Facts
- Found matches for mem::search in search.ts, working-memory.ts, and enrich.ts
- mem::search requires a non-empty string query and positive integer limit
- mem::search supports formats: 'full', 'compact', or 'narrative'
- mem::search implements agent-scope isolation via REST /search
- mem::export is registered in export-import.ts

## Concepts
- memory management
- agent-scope isolation
- mem:: namespace
- function registration

## Files
- `/Users/davec/MCP_Local/agentmemory/src/functions/working-memory.ts`
- `/Users/davec/MCP_Local/agentmemory/src/functions/search.ts`
- `/Users/davec/MCP_Local/agentmemory/src/functions/enrich.ts`
- `/Users/davec/MCP_Local/agentmemory/src/functions/export-import.ts`

_Importance: 5 · Confidence: 1_
