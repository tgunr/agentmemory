---
type: Observation
title: NextCloud calendar_list_events tool schema retrieved
description: Tool introspection via tool_describe for MCP NextCloud calendar listing
resource: agentmemory://observation/obs_mwdm8rh2_4fd639d6ba84
tags: ["NextCloud calendar MCP", "tool schema introspection", "calendar event listing", "ISO date range filtering", "observation"]
timestamp: 2026-11-12T14:01:05.554749+00:00
source: agentmemory
session_id: local-aa984cfd933ac53ee3216315035c0eb0ac2e7c81d43d6da9912e339a5052a2d1
importance: 2
confidence: 1
---
# Summary

A tool_describe call returned the schema for the NextCloud calendar_list_events MCP tool. This clarifies that all three parameters (calendar, from, to) are optional, so calling it with no arguments lists events for the next 7 days; ISO date strings are bounded to 10-40 characters and no extra properties are allowed.

## Facts
- Tool name: mcp__NextCloud__calendar_list_events
- Purpose: lists calendar events in a time range, defaulting to the next 7 days
- Optional parameter "calendar": string, calendar path, minLength 1, maxLength 1024
- Optional parameter "from": string, start ISO date, minLength 10, maxLength 40
- Optional parameter "to": string, end ISO date, minLength 10, maxLength 40
- No required parameters; additionalProperties is false

## Concepts
- NextCloud calendar MCP
- tool schema introspection
- calendar event listing
- ISO date range filtering

_Importance: 2 · Confidence: 1_
