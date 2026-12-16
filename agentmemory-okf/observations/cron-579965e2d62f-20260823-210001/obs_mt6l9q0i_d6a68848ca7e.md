---
type: discovery
title: Discover Apple Calendar MCP Tool
description: Tool definition for mcp__apple_mcp__calendar
resource: agentmemory://observation/obs_mt6l9q0i_d6a68848ca7e
tags: ["MCP tool", "calendar management", "ISO date format", "Apple Calendar", "discovery"]
timestamp: 2026-08-24T02:00:20.464900+00:00
source: agentmemory
session_id: cron_579965e2d62f_20260823_210001
importance: 3
confidence: 1
---
# Summary

The agent discovered the capabilities and parameter schema for the Apple Calendar MCP tool. This tool allows for searching, opening, listing, and creating calendar events within the Apple Calendar application.

## Facts
- The tool supports operations: 'search', 'open', 'list', and 'create'
- Search requires 'searchText' and supports ISO date ranges (fromDate, toDate)
- Create operation requires 'title', 'startDate', and 'endDate'
- The tool can specify a 'calendarName' for event creation

## Concepts
- MCP tool
- calendar management
- ISO date format
- Apple Calendar

_Importance: 3 · Confidence: 1_
