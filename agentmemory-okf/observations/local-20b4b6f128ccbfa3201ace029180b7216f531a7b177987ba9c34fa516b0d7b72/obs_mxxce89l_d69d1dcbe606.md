---
type: CommandRun
title: Current location fetched via MCP tool
description: post_tool_call hook recorded successful location query
resource: agentmemory://observation/obs_mxxce89l_d69d1dcbe606
tags: ["MCP tool call", "GeoCoordinates", "current location", "Schema.org", "commandrun"]
timestamp: 2026-12-21T14:00:30.297923+00:00
source: agentmemory
session_id: local-20b4b6f128ccbfa3201ace029180b7216f531a7b177987ba9c34fa516b0d7b72
importance: 2
confidence: 1
---
# Summary

A post_tool_call hook captured the result of the MCP location_current tool, which successfully returned current GeoCoordinates in Schema.org format. The location is approximately latitude 30.3968, longitude -95.4246, elevation 0. The call completed in 10ms with no errors as part of a cron-scheduled task.

## Facts
- Tool: mcp__iMCP__location_current
- Status: ok, duration 10 ms, no error
- Latitude: 30.396789549999987, Longitude: -95.42456816999997, Elevation: 0
- Schema.org GeoCoordinates format returned
- Task ID: cron:a9b330e497a5:bbae22f4e2a140f19def2ee6d09a9e67
- Timestamp: 2026-12-21T14:00:30.297923+00:00

## Concepts
- MCP tool call
- GeoCoordinates
- current location
- Schema.org

_Importance: 2 · Confidence: 1_
