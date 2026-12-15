---
type: discovery
title: Discover iMCP tools for events and location
description: Inspecting capabilities of MCP tools via tool_describe
resource: agentmemory://observation/obs_mupjkwtl_b6ef00d0569b
tags: ["calendar event filtering", "MCP tools", "geospatial data", "iMCP", "discovery"]
timestamp: 2026-10-01T13:00:22.945457+00:00
source: agentmemory
session_id: cron_a9b330e497a5_20261001_080016
importance: 3
confidence: 1
---
# Summary

The agent inspected the available MCP tools to understand how to interact with calendars and location services. This reveals the schema for fetching event data and determining the user's current position.

## Facts
- mcp__iMCP__events_fetch allows filtering calendar events by availability, calendars, time range, query, and status.
- mcp__iMCP__events_fetch parameters include 'availability' (busy, free, tentative, unavailable) and 'status' (none, tentative, confirmed, canceled).
- mcp__iMCP__location_current retrieves the user's current location.

## Concepts
- calendar event filtering
- MCP tools
- geospatial data
- iMCP

_Importance: 3 · Confidence: 1_
