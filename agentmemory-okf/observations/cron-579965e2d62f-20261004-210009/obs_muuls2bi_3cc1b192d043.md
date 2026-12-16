---
type: discovery
title: Discover Calendar Tools
description: Inspecting MCP calendar and event fetching tools
resource: agentmemory://observation/obs_muuls2bi_3cc1b192d043
tags: ["MCP", "calendar management", "event filtering", "ISO 8601", "discovery"]
timestamp: 2026-10-05T02:00:46.780545+00:00
source: agentmemory
session_id: cron_579965e2d62f_20261004_210009
importance: 3
confidence: 1
---
# Summary

The agent inspected the definitions of available calendar management tools. This provides the capability to search, create, and list events via Apple Calendar and perform advanced filtered event fetching.

## Facts
- mcp__apple_mcp__calendar supports 'search', 'open', 'list', and 'create' operations.
- mcp__apple_mcp__calendar requires 'operation' parameter and specific fields based on operation (e.g., title/dates for 'create').
- mcp__iMCP__events_fetch provides advanced filtering: availability, status, recurrence, and calendar names.
- mcp__iMCP__events_fetch uses ISO date-time strings for 'start' and 'end' parameters.

## Concepts
- MCP
- calendar management
- event filtering
- ISO 8601

_Importance: 3 · Confidence: 1_
