---
type: discovery
title: Tool Definitions Discovery
description: Inspecting MCP and session search tools
resource: agentmemory://observation/obs_mxneh5uj_eaae3a78b96e
tags: ["MCP tools", "FTS5 search", "calendar event filtering", "conversation history retrieval", "discovery"]
timestamp: 2026-12-14T15:01:04.603386+00:00
source: agentmemory
session_id: local-efa78cb7be9c882def454e61961c8b88944842ae3fb64fda96911803e89664e5
importance: 3
confidence: 1
---
# Summary

The agent queried the definitions of available tools to understand how to interact with calendars, reminders, and conversation history. This enables searching for past context and managing scheduled items.

## Facts
- mcp__iMCP__events_fetch allows filtering calendar events by availability, calendars, time range, status, and query.
- mcp__iMCP__reminders_fetch allows fetching reminders by completion status, lists, time range, and query.
- session_search provides access to past Hermes conversations via FTS5, supporting discovery (query), scrolling (session_id + around_message_id), and full reading (session_id).

## Concepts
- MCP tools
- FTS5 search
- calendar event filtering
- conversation history retrieval

_Importance: 3 · Confidence: 1_
