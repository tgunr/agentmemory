---
type: Search
title: Search for lazy-loading in MCP config and tools
description: Inspect lazy MCP server registration and reconnect logic
resource: agentmemory://observation/obs_mxz274t1_fea604ec21cb
tags: ["MCP lazy loading", "lazy server registration", "lazy reconnect", "search"]
timestamp: 2026-12-22T18:50:35.413617+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

Searched MCP handler and manager code for "lazy" to understand how lazy-loaded MCP servers are registered, cached, and reconnected. The implementation spans both files: handlers.py registers lazy servers into _store, while manager.py resolves the lazy flag, registers from cache, ensures connections, and reconnects on demand.

## Facts
- Lazy flag is read via _resolve_server_lazy(name, config) using _parse_boolish(config.get("lazy", False), default=False)
- Lazy server state is stored in _store.lazy_configs, _store.lazy_fingerprints, and _store.lazy_tool_names keyed by server key
- _register_lazy_from_cache(new_servers) registers lazy tools from cache and returns lazy_registered, lazy_server_count
- _ensure_lazy_server_connected(server_name) connects a lazy server on demand
- _request_lazy_reconnect(server_name, server) handles reconnecting lazy servers
- Handlers register lazy servers with lazy=True at line 1756, storing config, fingerprint, and tool names
- Lazy servers are detected by checking if key is in _store.lazy_configs

## Concepts
- MCP lazy loading
- lazy server registration
- lazy reconnect

## Files
- `hermes-agent/tools/mcp/handlers.py`
- `hermes-agent/tools/mcp/manager.py`

_Importance: 5 · Confidence: 1_
