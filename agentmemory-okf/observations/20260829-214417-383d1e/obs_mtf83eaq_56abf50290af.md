---
type: Search
title: Found reload and cache patterns across tui_gateway Python files
description: Searched *.py for reload methods and cache variables in hermes-agent tui_gateway
resource: agentmemory://observation/obs_mtf83eaq_56abf50290af
tags: ["RPC method registration", "MCP server reload", "in-memory caching", "search"]
timestamp: 2026-08-30T03:01:25.918175+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 5
confidence: 1
---
# Summary

A file search across the tui_gateway directory identified reload mechanism implementations and caching patterns. The results show reload.mcp and reload.env RPC methods defined via @method decorators, a reload_mcp handler in host_supervisor, and two cache structures (_DIR_EXISTS_CACHE and _FUZZY_CACHE) in server.py that control directory existence checks and fuzzy file search performance. This establishes where MCP server reload logic and caching thresholds live in the codebase.

## Facts
- Searched /Users/davec/.hermes/hermes-agent/tui_gateway for *.py files matching reload/cache patterns
- 27 total matches across 5 files: methods_tools.py, host_supervisor.py, methods_complete.py, compute_host.py, server.py
- @method("reload.mcp") defined in methods_tools.py line 107; @method("reload.env") at line 257
- reload_mcp handler in host_supervisor.py line 273; route "reload.mcp" set to "run-concurrent" at line 34
- _DIR_EXISTS_CACHE dict defined in server.py line 15022; cleared at line 15046
- _FUZZY_CACHE_TTL_S = 5.0 and _FUZZY_CACHE_MAX_FILES = 20000 in server.py lines 15337-15338
- reload.mcp runs on RPC pool (_LONG_HANDLERS) and shuts down/rediscovers every MCP server

## Concepts
- RPC method registration
- MCP server reload
- in-memory caching

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/host_supervisor.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_complete.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/compute_host.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 5 · Confidence: 1_
