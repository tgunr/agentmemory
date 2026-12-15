---
type: discovery
title: Discover MCP Tools: Calendar and Location
description: Tool definitions for Apple Calendar and current location services
resource: agentmemory://observation/obs_muqbh901_4bee9eee374c
tags: ["MCP tools", "calendar management", "location services", "ISO 8601 dates", "discovery"]
timestamp: 2026-10-02T02:01:21.359312+00:00
source: agentmemory
session_id: cron_579965e2d62f_20261001_210100
importance: 3
confidence: 1
---
# Summary

The agent discovered available MCP tools for managing Apple Calendar events and retrieving current location data. This enables integration with user schedules and geo-spatial context.

## Facts
- mcp__apple_mcp__calendar supports operations: search, open, list, and create
- Calendar tool requires ISO format for dates (fromDate, toDate, startDate, endDate)
- mcp__iMCP__location_current provides the user's current location with no parameters

## Concepts
- MCP tools
- calendar management
- location services
- ISO 8601 dates

_Importance: 3 · Confidence: 1_
