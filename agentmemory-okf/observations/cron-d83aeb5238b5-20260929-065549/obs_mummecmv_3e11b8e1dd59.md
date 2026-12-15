---
type: discovery
title: Discover Apple MCP Tools
description: Tool descriptions for Calendar and Reminders MCP servers
resource: agentmemory://observation/obs_mummecmv_3e11b8e1dd59
tags: ["MCP (Model Context Protocol)", "Apple Calendar API", "Apple Reminders API", "ISO 8601 date format", "discovery"]
timestamp: 2026-09-29T11:55:57.171854+00:00
source: agentmemory
session_id: cron_d83aeb5238b5_20260929_065549
importance: 3
confidence: 1
---
# Summary

The agent inspected the available tools for the Apple MCP implementation. This revealed the schema and required parameters for interacting with Apple Calendar and Reminders applications.

## Facts
- mcp__apple_mcp__calendar supports search, open, list, and create operations
- mcp__apple_mcp__calendar operations use ISO format for dates
- mcp__apple_mcp__reminders supports list, search, open, create, and listById operations
- mcp__apple_mcp__reminders allows targeting specific lists via listName or listId

## Concepts
- MCP (Model Context Protocol)
- Apple Calendar API
- Apple Reminders API
- ISO 8601 date format

_Importance: 3 · Confidence: 1_
