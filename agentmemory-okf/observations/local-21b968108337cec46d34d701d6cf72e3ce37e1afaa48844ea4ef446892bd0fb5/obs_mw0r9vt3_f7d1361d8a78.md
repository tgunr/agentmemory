---
type: discovery
title: NextCloud MCP Tool Definitions
description: Discovered capabilities for calendar, tasks, and mail via NextCloud MCP
resource: agentmemory://observation/obs_mw0r9vt3_f7d1361d8a78
tags: ["MCP (Model Context Protocol)", "NextCloud API", "VTODO", "ISO date format", "discovery"]
timestamp: 2026-11-03T14:00:55.617947+00:00
source: agentmemory
session_id: local-21b968108337cec46d34d701d6cf72e3ce37e1afaa48844ea4ef446892bd0fb5
importance: 3
confidence: 1
---
# Summary

The agent inspected the tool definitions for the NextCloud MCP server. This provides the necessary schema for interacting with calendars, tasks, and mail accounts within the NextCloud ecosystem.

## Facts
- mcp__NextCloud__calendar_list_events allows listing events by calendar path and ISO date range (from/to).
- mcp__NextCloud__tasks_list_calendars retrieves calendars supporting VTODO (tasks).
- mcp__NextCloud__mail_list_accounts provides IDs, names, and addresses for local mail accounts; it is a read-only operation.

## Concepts
- MCP (Model Context Protocol)
- NextCloud API
- VTODO
- ISO date format

_Importance: 3 · Confidence: 1_
