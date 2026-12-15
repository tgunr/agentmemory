---
type: CommandRun
title: Get Current Location Coordinates
description: AI agent retrieved current location coordinates
resource: agentmemory://observation/obs_mwtc2m5s_b75f1b826f68
tags: ["commandrun"]
timestamp: 2026-11-23T14:00:41.388596+00:00
source: agentmemory
session_id: local-fe1050ec9845ffa53ad2ff946e656b3871f0082defec7ce2e61b9cc13f0b9b65
importance: 3
confidence: 0.85
---
# Summary

The AI agent executed the 'mcp__iMCP__location_current' tool to fetch the current geographic coordinates, resulting in a GeoCoordinates object with elevation 0, latitude 30.396776, and longitude -95.424568. This data likely represents the location's latitude and longitude.

## Facts
- Tool: mcp__iMCP__location_current
- Input: {}
- Output: {"@context":"https://schema.org","@type":"GeoCoordinates","elevation":0,"latitude":30.39677618366539,"longitude":-95.42456817325606}

## Files
- `/output/location_coordinates.json`

_Importance: 3 · Confidence: 0.85_
