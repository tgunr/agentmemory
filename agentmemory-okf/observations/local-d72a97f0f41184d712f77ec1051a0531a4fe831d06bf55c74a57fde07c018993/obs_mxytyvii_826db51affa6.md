---
type: discovery
title: Tool descriptions for events_fetch, reminders_fetch, session_search
description: Retrieved parameter schemas for three MCP/Hermes tools
resource: agentmemory://observation/obs_mxytyvii_826db51affa6
tags: ["MCP tools", "calendar integration", "reminders integration", "session search FTS5", "discovery"]
timestamp: 2026-12-22T15:00:13.194777+00:00
source: agentmemory
session_id: local-d72a97f0f41184d712f77ec1051a0531a4fe831d06bf55c74a57fde07c018993
importance: 2
confidence: 1
---
# Summary

A tool_describe call returned full parameter schemas for three tools. events_fetch and reminders_fetch support flexible date-range and text filtering against calendar/reminders apps. session_search provides FTS5-backed conversation history search with multiple navigation modes including scrolling around message anchors.

## Facts
- mcp__iMCP__events_fetch: fetch calendar events with filters availability, calendars, end, hasAlarms, includeAllDay, isRecurring, query, start, status
- mcp__iMCP__reminders_fetch: fetch reminders with filters completed, end, lists, query, start
- session_search: five shapes — query discovery, session_id+around_message_id scroll, query+session_id search inside session, session_id alone read session, no args browse recent
- session_search resolves @session:profile/id links by splitting on '/'
- session_search results are actual DB messages, not LLM summaries

## Concepts
- MCP tools
- calendar integration
- reminders integration
- session search FTS5

_Importance: 2 · Confidence: 1_
