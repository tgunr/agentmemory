---
type: CommandRun
title: Grep agentmemory dist for routes and facets/stats references
description: Searched ~/MCP_Local/agentmemory/dist/*.mjs for Express route patterns and facets/stats occurrences
resource: agentmemory://observation/obs_mthm10uz_8e67514cad35
tags: ["grep pattern search", "Express route handlers", "facets/stats", "MCP agentmemory dist build", "commandrun"]
timestamp: 2026-08-31T19:07:02.168472+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 3
confidence: 1
---
# Summary

A terminal command searched the compiled agentmemory bundle for Express-style route handlers matching /agentmemory and counted references to facets/stats across the dist output. The route pattern search found no matches, while facets/stats appears exactly once in both index.mjs and src-QiFI8KA-.mjs, indicating the stats facet endpoint is present in the built distribution.

## Facts
- Command ran: grep for app|server|route.get|post(\"/agentmemory patterns in dist/index.mjs, then count 'facets/stats' across all dist/*.mjs files
- First grep (route patterns) returned no matches before the separator
- index.mjs contains exactly 1 occurrence of 'facets/stats'
- src-QiFI8KA-.mjs contains exactly 1 occurrence of 'facets/stats'
- All other dist .mjs files (cli, config, connect, image-refs, keyed-mutex, logger, schema, standalone, tools-registry) contain 0 occurrences
- Exit code 0, no error reported

## Concepts
- grep pattern search
- Express route handlers
- facets/stats
- MCP agentmemory dist build

## Files
- `~/MCP_Local/agentmemory/dist/index.mjs`
- `~/MCP_Local/agentmemory/dist/src-QiFI8KA-.mjs`

_Importance: 3 · Confidence: 1_
