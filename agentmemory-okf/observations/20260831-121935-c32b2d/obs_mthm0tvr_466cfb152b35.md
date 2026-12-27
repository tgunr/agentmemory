---
type: CommandRun
title: Searched agentmemory dist for facet route definitions
description: grep on ~/MCP_Local/agentmemory/dist/index.mjs
resource: agentmemory://observation/obs_mthm0tvr_466cfb152b35
tags: ["agentmemory", "facet routes", "bundled JavaScript", "commandrun"]
timestamp: 2026-08-31T19:06:53.122805+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 3
confidence: 1
---
# Summary

Ran grep against the bundled agentmemory dist to identify facet route definitions and inspect the stats facet implementation. Found query, remove, and stats facets, but the stats facet string appears without visible surrounding code context in the output.

## Facts
- Three facet strings found: facets/query, facets/remove, facets/stats
- Second grep for "facets/stats" returned no surrounding context (output ended at "---")
- File searched: ~/MCP_Local/agentmemory/dist/index.mjs
- Command exit code: 0, no errors

## Concepts
- agentmemory
- facet routes
- bundled JavaScript

## Files
- `~/MCP_Local/agentmemory/dist/index.mjs`

_Importance: 3 · Confidence: 1_
