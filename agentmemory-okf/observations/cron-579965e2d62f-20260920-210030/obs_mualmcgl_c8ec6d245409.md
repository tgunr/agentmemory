---
type: discovery
title: Tool definitions for Apple Calendar and macOS System Info
description: Investigating available MCP tools for calendar and system management
resource: agentmemory://observation/obs_mualmcgl_c8ec6d245409
tags: ["MCP tools", "Apple Calendar API", "macOS system monitoring", "ISO 8601 date formats", "discovery"]
timestamp: 2026-09-21T02:00:56.466785+00:00
source: agentmemory
session_id: cron_579965e2d62f_20260920_210030
importance: 2
confidence: 1
---
# Summary

The agent discovered the capabilities of two MCP tools. One allows for managing Apple Calendar events (searching, listing, creating), and the other retrieves macOS system diagnostics.

## Facts
- mcp__apple_mcp__calendar supports 'search', 'open', 'list', and 'create' operations.
- Calendar operations use ISO format strings for date ranges (fromDate, toDate).
- mcp__macos_community__systemInfo provides metrics for 'cpu', 'memory', 'disk', 'network', or 'all'.

## Concepts
- MCP tools
- Apple Calendar API
- macOS system monitoring
- ISO 8601 date formats

_Importance: 2 · Confidence: 1_
