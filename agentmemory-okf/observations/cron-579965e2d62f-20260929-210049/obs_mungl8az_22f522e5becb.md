---
type: discovery
title: Discover Apple Calendar MCP tool
description: Inspection of mcp__apple_mcp__calendar tool capabilities
resource: agentmemory://observation/obs_mungl8az_22f522e5becb
tags: ["MCP", "Apple Calendar", "calendar management", "ISO 8601 date format", "discovery"]
timestamp: 2026-09-30T02:01:06.633683+00:00
source: agentmemory
session_id: cron_579965e2d62f_20260929_210049
importance: 3
confidence: 1
---
# Summary

The agent inspected the Apple Calendar MCP tool to understand its schema. This enables the agent to programmatically manage calendar events such as searching for existing appointments or scheduling new ones.

## Facts
- Tool allows search, open, list, and create operations for Apple Calendar
- Search requires searchText; create requires title, startDate, and endDate
- Supports date range filtering via fromDate and toDate in ISO format
- Supports all-day events and specific calendar selection

## Concepts
- MCP
- Apple Calendar
- calendar management
- ISO 8601 date format

_Importance: 3 · Confidence: 1_
