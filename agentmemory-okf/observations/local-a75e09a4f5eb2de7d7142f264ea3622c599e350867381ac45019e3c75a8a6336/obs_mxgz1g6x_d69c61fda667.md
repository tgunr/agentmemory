---
type: Search
title: Tool search results for calendar, weather, and reminders
description: Resolved MCP tool names for calendar events, reminders, and weather lookup
resource: agentmemory://observation/obs_mxgz1g6x_d69c61fda667
tags: ["tool_search", "MCP tools", "calendar events", "reminders", "weather forecast", "search"]
timestamp: 2026-12-10T03:02:20.217239+00:00
source: agentmemory
session_id: local-a75e09a4f5eb2de7d7142f264ea3622c599e350867381ac45019e3c75a8a6336
importance: 2
confidence: 1
---
# Summary

A tool search was run to locate capabilities for calendar events, weather forecasts, and reminders. Calendar and reminder queries resolved to concrete MCP tools, while weather had no lexical match but showed many connected sources that should be retried with service-specific names. This helps choose the right tool before making external calls.

## Facts
- tool_search returned total_available 3402 tools and matched 3 queries.
- Calendar query matched mcp__iMCP__events_fetch and mcp__cloudflare__zeroTrust_riskScoring_eventClusters_list.
- mcp__iMCP__events_fetch has description "Get events from the calendar with flexible filtering options" and no required parameters.
- mcp__cloudflare__zeroTrust_riskScoring_eventClusters_list lists risk events grouped by calendar day, max 25 events per cluster, time range at most 30 days, and reads at most 180 days before current time.
- Weather query returned no lexical matches, but 18 connected sources remain available, including BTT with 18 tools, agentmemory with 54, apple-mcp with 8, browser with 1, cloudflare with 3083, comfyui with 100, computer_use with 1, docmost with 11, elevenlabs_music with 8, iMCP with 21, image_gen with 1, redmine with 90, session_search with 1, terminal with 1, todo with 1, tts with 1, web-search-plus with 1, and x_search with 1.
- Reminders query matched mcp__iMCP__reminders_create, mcp__iMCP__reminders_fetch, mcp__iMCP__reminders_lists, and mcp__apple_mcp__reminders.
- mcp__iMCP__reminders_create requires title and creates a new reminder; mcp__iMCP__reminders_fetch retrieves reminders with flexible filtering; mcp__iMCP__reminders_lists lists reminder lists; mcp__apple_mcp__reminders requires operation and supports searching, creating, and opening Apple Reminders.

## Concepts
- tool_search
- MCP tools
- calendar events
- reminders
- weather forecast

_Importance: 2 · Confidence: 1_
