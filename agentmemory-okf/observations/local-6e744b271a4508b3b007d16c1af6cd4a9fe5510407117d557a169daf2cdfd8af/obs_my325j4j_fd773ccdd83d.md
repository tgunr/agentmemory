---
type: CommandRun
title: MCP iMCP location_current returned GeoCoordinates
description: Post-tool-call hook output from location service
resource: agentmemory://observation/obs_my325j4j_fd773ccdd83d
tags: ["geolocation", "MCP tool call", "GeoCoordinates", "commandrun"]
timestamp: 2026-12-25T14:00:25.363766+00:00
source: agentmemory
session_id: local-6e744b271a4508b3b007d16c1af6cd4a9fe5510407117d557a169daf2cdfd8af
importance: 2
confidence: 1
---
# Summary

A post_tool_call hook captured the successful execution of the MCP iMCP location_current tool, which returned current geographic coordinates as a schema.org GeoCoordinates object. The call completed in 24 ms with no errors, providing latitude, longitude, and elevation data. This observation records the raw tool output and metadata for memory compression.

## Facts
- Tool: mcp__iMCP__location_current
- Status: ok, no error, duration 24 ms
- Result: GeoCoordinates latitude 30.396789549999987, longitude -95.42456816999997, elevation 0
- Context: https://schema.org, @type GeoCoordinates
- Task ID: cron:a9b330e497a5:d7b8043fc9524f8f8dd16f317e5c23a6

## Concepts
- geolocation
- MCP tool call
- GeoCoordinates

## Files
- `mcp__iMCP__location_current`

_Importance: 2 · Confidence: 1_
