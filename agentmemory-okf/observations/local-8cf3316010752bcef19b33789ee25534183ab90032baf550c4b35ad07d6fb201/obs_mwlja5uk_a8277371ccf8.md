---
type: discovery
title: NextCloud Calendar MCP Tools Discovered
description: Inspection of available NextCloud calendar management tools
resource: agentmemory://observation/obs_mwlja5uk_a8277371ccf8
tags: ["MCP", "NextCloud API", "calendar management", "ISO date strings", "discovery"]
timestamp: 2026-11-18T03:00:21.400836+00:00
source: agentmemory
session_id: local-8cf3316010752bcef19b33789ee25534183ab90032baf550c4b35ad07d6fb201
importance: 3
confidence: 1
---
# Summary

The agent inspected the schema for NextCloud calendar tools. This provides the necessary capability to list available calendars and query specific event timeframes via ISO date strings.

## Facts
- mcp__NextCloud__calendar_list_calendars lists all visible calendars for the user.
- mcp__NextCloud__calendar_list_events retrieves events within a time range.
- calendar_list_events supports optional 'calendar' path, 'from' (start ISO date), and 'to' (end ISO date) parameters.

## Concepts
- MCP
- NextCloud API
- calendar management
- ISO date strings

_Importance: 3 · Confidence: 1_
