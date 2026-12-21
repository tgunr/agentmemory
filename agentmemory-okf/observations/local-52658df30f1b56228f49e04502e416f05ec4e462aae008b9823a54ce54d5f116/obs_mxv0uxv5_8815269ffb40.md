---
type: Search
title: Tool search for Google Calendar event listing
description: Post-tool-call observation for tool_search with calendar queries
resource: agentmemory://observation/obs_mxv0uxv5_8815269ffb40
tags: ["tool_search", "Google Calendar connector", "calendar event listing", "connectors__googlecalendar__EVENTS_LIST_ALL_CALENDARS", "search"]
timestamp: 2026-12-19T23:02:02.225978+00:00
source: agentmemory
session_id: local-52658df30f1b56228f49e04502e416f05ec4e462aae008b9823a54ce54d5f116
importance: 3
confidence: 1
---
# Summary

The agent ran a tool_search for calendar-related functionality, targeting tomorrow's events and Google Calendar scheduling. The search returned a strong match in connectors__googlecalendar__EVENTS_LIST_ALL_CALENDARS, which lists and deduplicates events across calendars for a time range, plus FIND_FREE_SLOTS for availability queries. This identifies the correct Google Calendar connector tools needed to fulfill calendar event retrieval tasks.

## Facts
- Tool name: tool_search, status: ok, duration: 6581ms, no error
- Queries: "calendar list events for tomorrow", "google calendar schedule"
- Strong match: connectors__googlecalendar__EVENTS_LIST_ALL_CALENDARS (tier: strong, missing: []), requires time_min and time_max
- Secondary match: connectors__googlecalendar__FIND_FREE_SLOTS for free slot queries
- Total available: 3283 tools; Cloudflare MCP partial matches include event clusters, enabled domains, and billing spend policies

## Concepts
- tool_search
- Google Calendar connector
- calendar event listing
- connectors__googlecalendar__EVENTS_LIST_ALL_CALENDARS

_Importance: 3 · Confidence: 1_
