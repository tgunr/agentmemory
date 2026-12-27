---
type: Search
title: Tool search found calendar, session, and task tools
description: Queries for calendar events, recent sessions, and upcoming tasks returned 3170 available tools
resource: agentmemory://observation/obs_my09fhwo_6ab8738a3f04
tags: ["tool_search", "Google Calendar events list", "Google Tasks list all tasks", "session search", "MCP and connector tool discovery", "sync token filtering", "search"]
timestamp: 2026-12-23T15:00:49.128252+00:00
source: agentmemory
session_id: local-5e7d3a44f947491c70cbe2199e7ea0924ae8ea7420ff91ed58a316da50d2c614
importance: 3
confidence: 1
---
# Summary

The agent searched the available tool registry to locate capabilities for calendar events, recent sessions, and upcoming tasks. The search identified Google Calendar and Google Tasks as strong direct matches, with several partial or unrelated alternatives. This matters because the agent can now choose the appropriate connector or MCP tool for the requested actions.

## Facts
- tool_search received queries: calendar list events, session_search recent, task list upcoming; status ok and duration_ms 5971.
- total_available was 3170.
- For calendar list events, strong matches were mcp__cloudflare__zeroTrust_riskScoring_eventClusters_list and connectors__googlecalendar__EVENTS_LIST; payPerUse_enabledDomains_list, billing_spendPolicies_audit_list, and payPerUse_enabledPublishers_list were partial missing events.
- connectors__googlecalendar__EVENTS_LIST lists or incrementally synchronizes calendar events, defaulting to the connected user primary calendar; supports timeMin/timeMax, singleEvents, showDeleted, query, orderBy, pageToken, and syncToken.
- A sync token cannot be combined with event, text, property, time, update-time, or ordering filters.
- For session_search recent, strong matches were session_search, connectors__notion__SEARCH_NOTION_PAGE, connectors__apollo__SEARCH_CONTACTS, and connectors__granola_mcp__SEARCH_TRANSCRIPTS; mcp__agentmemory__memory_sessions was partial missing search.
- For task list upcoming, strong match was connectors__googletasks__LIST_ALL_TASKS; mcp__cloudflare__ai_tasks_list, todo_list, and pa were partial missing upcoming.

## Concepts
- tool_search
- Google Calendar events list
- Google Tasks list all tasks
- session search
- MCP and connector tool discovery
- sync token filtering

_Importance: 3 · Confidence: 1_
