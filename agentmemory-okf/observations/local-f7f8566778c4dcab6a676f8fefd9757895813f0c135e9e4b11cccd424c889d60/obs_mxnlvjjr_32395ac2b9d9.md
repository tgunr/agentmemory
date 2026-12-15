---
type: CommandRun
title: Fetch weather endpoint via curl
description: Querying weather.gov API for location metadata
resource: agentmemory://observation/obs_mxnlvjjr_32395ac2b9d9
tags: ["REST API", "JSON processing", "curl", "jq", "commandrun"]
timestamp: 2026-12-14T18:28:12.855074+00:00
source: agentmemory
session_id: local-f7f8566778c4dcab6a676f8fefd9757895813f0c135e9e4b11cccd424c889d60
importance: 2
confidence: 1
---
# Summary

The terminal command successfully queried the weather.gov API using coordinates for Conroe, TX. It extracted the city, state, and the specific gridpoint forecast URL using jq.

## Facts
- Command executed: curl -fsSL --max-time 10 'https://api.weather.gov/points/30.3968,-95.4246' | jq -r '.properties | [.relativeLocation.properties.city,.relativeLocation.properties.state,.forecast] | @tsv'
- Result: Conroe, TX
- Forecast URL: https://api.weather.gov/gridpoints/HGX/61,123/forecast

## Concepts
- REST API
- JSON processing
- curl
- jq

## Files
- `https://api.weather.gov/points/30.3968,-95.4246`

_Importance: 2 · Confidence: 1_
