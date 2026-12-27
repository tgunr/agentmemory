---
type: discovery
title: api::memories endpoint implementation details
description: Found in ~/MCP_Local/agentmemory/dist/index.mjs
resource: agentmemory://observation/obs_mthl84vt_29decb231f2b
tags: ["agentmemory API", "memory pagination", "agent scoping", "discovery"]
timestamp: 2026-08-31T18:44:34.359178+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 5
confidence: 1
---
# Summary

The grep revealed the full implementation of the api::memories endpoint in the agentmemory dist bundle. It handles authentication, memory listing, agent-scoped filtering with wildcard and orphan support, count queries, and paginated results with a 5000 cap on limit.

## Facts
- Endpoint: sdk.registerFunction("api::memories") in dist/index.mjs
- Auth checked via checkAuth(req, secret)
- Lists memories from kv.list(KV.memories)
- Supports latest=true query param to filter isLatest memories
- Supports agentId query param with "*" wildcard for all agents
- Supports includeOrphans=true to include memories with undefined agentId
- Supports count=true returning total and latestCount
- Supports limit (max 5000) and offset pagination
- Default agentId filtering respects isAgentScopeIsolated() and getAgentId()

## Concepts
- agentmemory API
- memory pagination
- agent scoping

## Files
- `~/MCP_Local/agentmemory/dist/index.mjs`

_Importance: 5 · Confidence: 1_
