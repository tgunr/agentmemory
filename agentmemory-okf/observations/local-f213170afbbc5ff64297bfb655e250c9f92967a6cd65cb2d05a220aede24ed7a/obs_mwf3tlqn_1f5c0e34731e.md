---
type: discovery
title: Tool definitions for NextCloud and session search
description: Inspecting available tool capabilities
resource: agentmemory://observation/obs_mwf3tlqn_1f5c0e34731e
tags: ["FTS5 search", "VTODO", "NextCloud API", "session discovery", "conversation history", "discovery"]
timestamp: 2026-11-13T15:00:57.537047+00:00
source: agentmemory
session_id: local-f213170afbbc5ff64297bfb655e250c9f92967a6cd65cb2d05a220aede24ed7a
importance: 2
confidence: 1
---
# Summary

The agent is inspecting the definitions of specific tools, including NextCloud calendar integration and the internal session search mechanism. This information is necessary to understand how to query past interactions and access calendar data.

## Facts
- mcp__NextCloud__calendar_list_calendars: Lists user calendars.
- mcp__NextCloud__tasks_list_calendars: Lists calendars supporting VTODO tasks.
- session_search: FTS5-based tool to search, scroll, or read past Hermes conversations.
- session_search supports four shapes: discovery (query), scroll (session_id + around_message_id), read (session_id), and browse (no args).

## Concepts
- FTS5 search
- VTODO
- NextCloud API
- session discovery
- conversation history

_Importance: 2 · Confidence: 1_
