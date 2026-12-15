---
type: discovery
title: Tool Definitions Discovery
description: Inspecting available MCP and session tools
resource: agentmemory://observation/obs_mwxojjmu_687fa1ba8815
tags: ["MCP (Model Context Protocol)", "NextCloud integration", "FTS5 Full-Text Search", "VTODO calendar", "session management", "discovery"]
timestamp: 2026-11-26T15:00:51.366534+00:00
source: agentmemory
session_id: local-e3e6b2195573d562f8f5468508a4b1c8639b02873bdf37a1ed19b9e80910e766
importance: 3
confidence: 1
---
# Summary

The agent inspected the schemas for NextCloud calendar/task tools and the internal session search tool. This allows the agent to understand the parameter requirements for interacting with NextCloud and retrieving historical conversation context.

## Facts
- mcp__NextCloud__calendar_list_events: Lists events in a specified time range via ISO dates.
- mcp__NextCloud__tasks_list_tasks: Lists tasks from a VTODO calendar with support for category, parent subtask, and completion status filtering.
- session_search: Uses FTS5 to search or scroll through past Hermes conversations.

## Concepts
- MCP (Model Context Protocol)
- NextCloud integration
- FTS5 Full-Text Search
- VTODO calendar
- session management

_Importance: 3 · Confidence: 1_
