---
type: CommandRun
title: Checked qdrant-memory binary and Kilo permissions
description: Searched common binary locations and inspected Kilo config for qdrant tool access
resource: agentmemory://observation/obs_mt4dujjd_b30d5dc2950b
tags: ["qdrant-memory", "qdrant-multi", "Kilo MCP permissions", "vector database MCP server", "commandrun"]
timestamp: 2026-08-22T12:57:02.563649+00:00
source: agentmemory
session_id: 20260822_074946_306990
importance: 4
confidence: 1
---
# Summary

The command verified qdrant-memory binary availability across common locations and inspected Kilo's tool permission configuration. It found better-qdrant-mcp-server but no standalone qdrant-memory binary, and Kilo explicitly denies qdrant-memory tools in favor of qdrant-multi, which provides superset functionality.

## Facts
- better-qdrant-mcp-server binary found in /Users/davec/.local/bin/
- No qdrant-memory binary in /opt/homebrew/bin/, /usr/local/bin/, or /Users/davec/MCP_Local/
- Kilo config (~/.config/kilo/kilo.jsonc) lists qdrant tools: qdrant-multi_qdrant-list-collections, qdrant-memory_qdrant-find, qdrant-multi_qdrant-find, qdrant_list_collections, qdrant_search
- qdrant-memory_qdrant-find and qdrant-memory_qdrant-store are set to "deny" in Kilo permissions
- Kilo config comment indicates qdrant-memory is replaced by qdrant-multi as superset functionality

## Concepts
- qdrant-memory
- qdrant-multi
- Kilo MCP permissions
- vector database MCP server

## Files
- `/Users/davec/.local/bin/`
- `~/.config/kilo/kilo.jsonc`
- `/opt/homebrew/bin/`
- `/usr/local/bin/`
- `/Users/davec/MCP_Local/`

_Importance: 4 · Confidence: 1_
