---
type: Error
title: Maps API Error: Invalid POI category
description: Attempted to explore weather-related points of interest
resource: agentmemory://observation/obs_mtuvs2ix_0b80a86d4769
tags: ["POI category", "Maps API error handling", "spatial query", "error"]
timestamp: 2026-09-10T02:01:00.870575+00:00
source: agentmemory
session_id: cron_579965e2d62f_20260909_210045
importance: 3
confidence: 1
---
# Summary

The attempt to find weather-related points of interest failed because the "weather" category is invalid for the maps exploration tool. This indicates a mismatch between the requested category and the allowed POI (Point of Interest) types in the MapsService API.

## Facts
- Tool used: mcp__iMCP__maps_explore
- Coordinates: 44.9778, -93.265
- Error: MapsServiceError Code=7 (Invalid POI category)
- Provided category "weather" is not supported by the maps service

## Concepts
- POI category
- Maps API error handling
- spatial query

_Importance: 3 · Confidence: 1_
