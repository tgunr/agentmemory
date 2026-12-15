---
type: discovery
title: Search for Calendar MCP tools
description: Discovering tools to manage Apple Calendar and general calendar events
resource: agentmemory://observation/obs_mudgihgl_45a60d5a01b2
tags: ["MCP server", "Apple Calendar integration", "calendar management", "discovery"]
timestamp: 2026-09-23T02:01:16.769503+00:00
source: agentmemory
session_id: cron_579965e2d62f_20260922_210059
importance: 3
confidence: 1
---
# Summary

The agent searched for tools related to Apple Calendar and general calendar management. It successfully identified specific MCP tools provided by 'apple-mcp' and 'iMCP' for listing, fetching, and creating calendar events.

## Facts
- Found 'mcp__apple_mcp__calendar' for Apple Calendar app operations
- Found 'mcp__iMCP__calendars_list', 'mcp__iMCP__events_fetch', and 'mcp__iMCP__events_create' in the iMCP source
- Apple Calendar tool requires an 'operation' parameter
- iMCP events_create requires 'title', 'start', and 'end' parameters

## Concepts
- MCP server
- Apple Calendar integration
- calendar management

_Importance: 3 · Confidence: 1_
