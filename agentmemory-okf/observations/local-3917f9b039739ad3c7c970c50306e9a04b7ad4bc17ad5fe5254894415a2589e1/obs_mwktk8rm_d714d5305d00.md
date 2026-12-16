---
type: discovery
title: Tool Definitions Discovery
description: Inspecting available NextCloud and session search tools
resource: agentmemory://observation/obs_mwktk8rm_d714d5305d00
tags: ["NextCloud API", "FTS5 search", "VTODO calendar", "session retrieval", "discovery"]
timestamp: 2026-11-17T15:00:21.723669+00:00
source: agentmemory
session_id: local-3917f9b039739ad3c7c970c50306e9a04b7ad4bc17ad5fe5254894415a2589e1
importance: 3
confidence: 1
---
# Summary

The agent inspected the definitions of several tools, including NextCloud integration for calendars and tasks, as well as the internal session search utility. This information is necessary to understand the capabilities for interacting with external NextCloud data and retrieving historical context.

## Facts
- mcp__NextCloud__calendar_list_events: Lists events in a specified time range (ISO dates).
- mcp__NextCloud__tasks_list_tasks: Lists tasks from a VTODO calendar with support for categories, subtasks, and completion status.
- session_search: FTS5-powered search for past Hermes conversations with support for discovery, scrolling, and full session reading.

## Concepts
- NextCloud API
- FTS5 search
- VTODO calendar
- session retrieval

_Importance: 3 · Confidence: 1_
