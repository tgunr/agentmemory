---
type: Error
title: Tool description failed
description: Attempted to describe non-existent tool \"process_manage\"
resource: agentmemory://observation/obs_mw7ymm4v_1cedcd93c652
tags: ["tool discovery", "tool registry", "error"]
timestamp: 2026-11-08T15:01:10.157006+00:00
source: agentmemory
session_id: local-eb3262a9ff1b2c70c213150e480926fffcbce7105253a8814a297745e4e25791
importance: 2
confidence: 0.9
---
# Summary

The agent attempted to retrieve documentation for a tool named \"process_manage\", but the tool is not registered. This indicates either a typo in the tool name or that the tool registry is outdated and needs refreshing via tool_search.

## Facts
- The tool name \"process_manage\" was not found in the current tool registry
- The system suggests running tool_search to refresh available tools

## Concepts
- tool discovery
- tool registry

_Importance: 2 · Confidence: 0.9_
