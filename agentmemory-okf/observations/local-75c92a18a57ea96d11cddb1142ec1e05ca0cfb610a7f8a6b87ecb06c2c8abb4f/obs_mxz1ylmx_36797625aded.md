---
type: Error
title: SQLite MCP usage query failed with IndexError
description: Script querying state.db MCP tool calls crashed on tool_name parsing
resource: agentmemory://observation/obs_mxz1ylmx_36797625aded
tags: ["SQLite LIKE wildcard underscore", "MCP tool usage analytics", "error"]
timestamp: 2026-12-22T18:43:57.321726+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 4
confidence: 1
---
# Summary

A diagnostic script attempted to aggregate direct MCP tool-call usage across Hermes state databases. It failed because the SQL LIKE pattern 'mcp__%__%' uses underscores as wildcards, matching tool names that lack literal double underscores, causing the subsequent split('__') to return too few elements. The query needs a corrected filter (e.g., using instr or escaping underscores) before rerunning.

## Facts
- Command ran against ~/.hermes state databases (state.db and profile state.db files)
- Query selected tool_name, count, min/max timestamp from messages where tool_name like 'mcp__%__%'
- Crash at line 7: srv=name.split('__')[1] raised IndexError: list index out of range
- Root cause: SQLite LIKE treats '_' as single-char wildcard, so matched names without double underscores
- Exit code 1; no results printed

## Concepts
- SQLite LIKE wildcard underscore
- MCP tool usage analytics

## Files
- `~/.hermes/state.db`

_Importance: 4 · Confidence: 1_
