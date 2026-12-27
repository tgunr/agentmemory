---
type: CommandRun
title: Hermes MCP schema cache entry counts across profiles
description: Terminal command inspected mcp_schema_cache.json files in root and profile directories
resource: agentmemory://observation/obs_mxma69l4_b8326ef8ed26
tags: ["MCP schema cache", "Hermes profiles", "cache diagnostics", "JSON entry counting", "commandrun"]
timestamp: 2026-12-13T20:12:51.592969+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 3
confidence: 1
---
# Summary

A terminal command iterated through Hermes profile directories and counted entries in each mcp_schema_cache.json file. All profiles except default have existing cache files, with entry counts ranging from 14 to 24 servers. The diagnostic completed successfully and was auto-approved after being flagged by the command parser.

## Facts
- Command checked 8 cache locations: root cache plus profiles ai, cc, designer, ollama, systems, worker, and default
- Entry counts: root 24, ai 20, cc 21, designer 14, ollama 21, systems 24, worker 16
- Default profile cache at /Users/davec/.hermes/profiles/default/cache/mcp_schema_cache.json is MISSING
- All other profile cache files exist and contain valid JSON
- Command completed successfully with exit code 0 in 1248ms
- Command was flagged by command parser and auto-approved by smart approval

## Concepts
- MCP schema cache
- Hermes profiles
- cache diagnostics
- JSON entry counting

## Files
- `/Users/davec/.hermes/cache/mcp_schema_cache.json`
- `/Users/davec/.hermes/profiles/ai/cache/mcp_schema_cache.json`
- `/Users/davec/.hermes/profiles/cc/cache/mcp_schema_cache.json`
- `/Users/davec/.hermes/profiles/designer/cache/mcp_schema_cache.json`
- `/Users/davec/.hermes/profiles/ollama/cache/mcp_schema_cache.json`
- `/Users/davec/.hermes/profiles/systems/cache/mcp_schema_cache.json`
- `/Users/davec/.hermes/profiles/worker/cache/mcp_schema_cache.json`
- `/Users/davec/.hermes/profiles/default/cache/mcp_schema_cache.json`

_Importance: 3 · Confidence: 1_
