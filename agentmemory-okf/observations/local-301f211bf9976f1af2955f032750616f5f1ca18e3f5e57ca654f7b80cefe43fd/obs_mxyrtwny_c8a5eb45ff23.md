---
type: CommandRun
title: Current location retrieved via MCP tool
description: GeoCoordinates lookup returned OK
resource: agentmemory://observation/obs_mxyrtwny_c8a5eb45ff23
tags: ["geolocation", "GeoCoordinates", "schema.org", "commandrun"]
timestamp: 2026-12-22T14:00:22.174077+00:00
source: agentmemory
session_id: local-301f211bf9976f1af2955f032750616f5f1ca18e3f5e57ca654f7b80cefe43fd
importance: 3
confidence: 1
---
# Summary

A location lookup tool successfully returned the current geographic coordinates. The result is schema.org GeoCoordinates JSON with latitude, longitude, and elevation values, indicating successful geolocation retrieval.

## Facts
- Tool: mcp__iMCP__location_current, status: ok, duration: 15ms
- Coordinates: latitude 30.396789549999987, longitude -95.42456816999997, elevation 0
- Schema: https://schema.org, @type: GeoCoordinates
- Task ID: cron:a9b330e497a5:4cf19a76c317435c8b99f6b4851fbc1c
- No errors; tool_output contains valid JSON result

## Concepts
- geolocation
- GeoCoordinates
- schema.org

## Files
- `mcp__iMCP__location_current`

_Importance: 3 · Confidence: 1_
