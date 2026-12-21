---
type: CommandRun
title: Check MCP servers list for qdrant configuration
description: Searched Hermes and Kilo configs for qdrant entries
resource: agentmemory://observation/obs_mt4dstqa_aaf639ef9741
tags: ["MCP server configuration", "qdrant", "Kilo permissions", "Hermes config", "commandrun"]
timestamp: 2026-08-22T12:55:42.463671+00:00
source: agentmemory
session_id: 20260822_074946_306990
importance: 5
confidence: 1
---
# Summary

Ran a terminal command to inspect MCP server configurations for qdrant across Hermes and Kilo configs. Found that Kilo grants allow permissions to multiple qdrant tools while explicitly denying qdrant-memory_qdrant-find and qdrant-memory_qdrant-store, noting qdrant-multi as a superset. No qdrant entries were present in Hermes config files.

## Facts
- Kilo config allows qdrant-multi_qdrant-list-collections, qdrant-memory_qdrant-find, qdrant-multi_qdrant-find, qdrant_list_collections, and qdrant_search with "*": "allow"
- Kilo config denies qdrant-memory_qdrant-find and qdrant-memory_qdrant-store, with comment "// qdrant-memory -> qdrant-multi (superset functionality)"
- No qdrant matches found in ~/.hermes/config.yaml grep
- Hermes directory contains cache files, pending messages, and pairing files under /Users/davec/.hermes
- Searched ~/.hermes/config.yaml, ~/.config/kilo/kilo.jsonc, and all ~/.hermes config files (yaml/yml/json/jsonc)

## Concepts
- MCP server configuration
- qdrant
- Kilo permissions
- Hermes config

## Files
- `~/.config/kilo/kilo.jsonc`
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
