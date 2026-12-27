---
type: CommandRun
title: Investigation of MCP lazy server registration and schema cache
description: grep results from tools/mcp/*.py in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mxma5ugc_7155bc65cffb
tags: ["MCP lazy server registration", "schema cache manifest", "hermes-agent MCP tools", "commandrun"]
timestamp: 2026-12-13T20:12:31.980595+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

Ran a terminal grep to locate lazy-loading and schema-cache/manifest code in the MCP tools directory. Results show a write-through schema cache in handlers.py that persists server manifests so they can be registered lazily at startup without spawning child processes, with manager.py handling the actual lazy registration. connection.py tracks an editor-frozen manifest, and schema.py defines the cache filename mcp_schema_cache.json.

## Facts
- Command searched for "lazy" and schema-cache/manifest patterns across tools/mcp/*.py
- Files matching "lazy": __init__.py, connection.py, elicitation.py, errors.py, handlers.py, manager.py, models.py, runtime.py, transport.py
- connection.py defines _editor_frozen_manifest (line 140) and checks it at line 285
- handlers.py has _write_schema_cache() (line 1342) that persists manifest for lazy registration without spawning
- handlers.py line 1693: lazy startup registers from cached manifest with no child process
- manager.py line 410: registers lazy:true servers from schema-cache entry without connecting
- manager.py line 575 logs registered lazy tools from schema cache with no processes spawned
- schema.py line 25: _CACHE_FILENAME = "mcp_schema_cache.json"
- transport.py line 1205 references manifest path for npx

## Concepts
- MCP lazy server registration
- schema cache manifest
- hermes-agent MCP tools

## Files
- `tools/mcp/handlers.py`
- `tools/mcp/manager.py`
- `tools/mcp/connection.py`
- `tools/mcp/schema.py`
- `tools/mcp/transport.py`

_Importance: 5 · Confidence: 1_
