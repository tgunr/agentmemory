---
type: Search
title: Search for agentmemory/export pattern
description: Locating references to the export API endpoint
resource: agentmemory://observation/obs_mt5kaas6_a831d0c22eb2
tags: ["API endpoint", "MCP standalone", "trigger configuration", "search"]
timestamp: 2026-08-23T08:45:01.587925+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 3
confidence: 1
---
# Summary

The search identified two occurrences of the "/agentmemory/export" path. One is used in a direct tool call within the standalone MCP implementation, and the other is part of an API configuration in the triggers module.

## Facts
- Found 2 matches for the pattern "agentmemory/export"
- Match 1: /Users/davec/MCP_Local/agentmemory/src/mcp/standalone.ts at line 225 (handle.call usage)
- Match 2: /Users/davec/MCP_Local/agentmemory/src/triggers/api.ts at line 1392 (config object usage)

## Concepts
- API endpoint
- MCP standalone
- trigger configuration

## Files
- `/Users/davec/MCP_Local/agentmemory/src/mcp/standalone.ts`
- `/Users/davec/MCP_Local/agentmemory/src/triggers/api.ts`

_Importance: 3 · Confidence: 1_
