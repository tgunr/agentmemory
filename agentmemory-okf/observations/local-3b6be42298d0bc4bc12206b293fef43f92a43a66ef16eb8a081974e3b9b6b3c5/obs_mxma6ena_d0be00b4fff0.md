---
type: CommandRun
title: MCP lazy server resolution implementation found
description: Searched tools/mcp for _resolve_server_lazy and lazy config references
resource: agentmemory://observation/obs_mxma6ena_d0be00b4fff0
tags: ["MCP lazy server resolution", "lazy_configs", "per-server config gating", "commandrun"]
timestamp: 2026-12-13T20:12:58.150696+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

Grep revealed the MCP lazy server feature implementation: _resolve_server_lazy in manager.py gates per-server deferred connection based on config "lazy" key (default off), and handlers.py tracks lazy configs and fingerprints in the store. This establishes how lazy MCP servers are identified and registered on first tool use rather than at startup.

## Facts
- _resolve_server_lazy(name: str, config: dict) -> bool defined at tools/mcp/manager.py:223
- Returns _parse_boolish(config.get("lazy", False), default=False); lazy defers connect to first tool use, default OFF
- Used at manager.py:421 to skip non-lazy servers during lazy registration from cache
- handlers.py maintains _store.lazy_configs (line 1712) and _store.lazy_fingerprints (line 1713)
- Design from #56832 (Vansh5632); per-server gating pattern same as idle_timeout_seconds
- tools/mcp/config.py does not exist; lazy state lives in manager.py and handlers.py

## Concepts
- MCP lazy server resolution
- lazy_configs
- per-server config gating

## Files
- `tools/mcp/manager.py`
- `tools/mcp/handlers.py`

_Importance: 5 · Confidence: 1_
