---
type: discovery
title: Discover NextCloud Calendar Tool
description: Inspecting mcp__NextCloud__calendar_list_events schema
resource: agentmemory://observation/obs_mwxmeo4j_6399c3376aa4
tags: ["NextCloud API", "calendar events", "ISO date format", "discovery"]
timestamp: 2026-11-26T14:01:04.675807+00:00
source: agentmemory
session_id: local-35f894f03717ce6f15863e0f60169d77f004cdeaf97121a184c1da44d4693c48
importance: 3
confidence: 1
---
# Summary

The agent discovered the schema for the NextCloud calendar event listing tool. This allows for retrieving calendar events by specifying time ranges and optional calendar paths.

## Facts
- Tool name: mcp__NextCloud__calendar_list_events
- Functionality: Lists events in a time range (defaults to next 7 days)
- Parameters: calendar (string path), from (ISO date), to (ISO date)

## Concepts
- NextCloud API
- calendar events
- ISO date format

_Importance: 3 · Confidence: 1_
