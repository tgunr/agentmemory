---
type: discovery
title: Apple Notes MCP tool schema
description: Tool description for mcp__apple_mcp__notes
resource: agentmemory://observation/obs_mubdqk43_6011aef57850
tags: ["Apple Notes MCP", "note operations", "search/list/create", "discovery"]
timestamp: 2026-09-21T15:08:02.258607+00:00
source: agentmemory
session_id: 20260913_133442_df14f6
importance: 2
confidence: 1
---
# Summary

The agent inspected the Apple Notes MCP tool schema to understand available note operations. This defines how to search, list, or create notes through the MCP integration.

## Facts
- Tool mcp__apple_mcp__notes searches, retrieves, and creates notes in the Apple Notes app.
- Operation is an enum with values search, list, and create; operation is required.
- Search uses searchText; create requires title and body; folderName is optional for create and defaults to Claude.

## Concepts
- Apple Notes MCP
- note operations
- search/list/create

_Importance: 2 · Confidence: 1_
