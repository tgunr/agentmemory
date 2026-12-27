---
type: CommandRun
title: MCP schema cache filename location confirmed
description: grep and ls on hermes agent tools and profiles
resource: agentmemory://observation/obs_mxma661d_2422cc37c91b
tags: ["MCP schema cache", "hermes profiles", "commandrun"]
timestamp: 2026-12-13T20:12:46.993596+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 4
confidence: 1
---
# Summary

A terminal command searched for the MCP schema cache filename constant and checked for existing cache files across profiles. The constant is defined in tools/mcp/schema.py, but no cache files currently exist under any profile directory, though config.yaml files are present for seven profiles.

## Facts
- _CACHE_FILENAME = "mcp_schema_cache.json" is defined in tools/mcp/schema.py line 25
- tools/mcp/schema.py line 402 returns get_hermes_home() / "cache" / _CACHE_FILENAME
- No mcp_schema_cache.json files exist under ~/.hermes/profiles/*/
- config.yaml files exist for profiles: ai, cc, default, designer, ollama, systems, worker

## Concepts
- MCP schema cache
- hermes profiles

## Files
- `tools/mcp/schema.py`

_Importance: 4 · Confidence: 1_
