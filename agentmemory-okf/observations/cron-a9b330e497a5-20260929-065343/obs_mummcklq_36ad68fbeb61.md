---
type: Error
title: web_extract failed: Brave Search backend cannot extract URLs
description: NWS forecast page extraction blocked by search-only backend
resource: agentmemory://observation/obs_mummcklq_36ad68fbeb61
tags: ["web extraction backend configuration", "Brave Search API limitations", "NWS weather forecast retrieval", "tool configuration error", "error"]
timestamp: 2026-09-29T11:54:34.187901+00:00
source: agentmemory
session_id: cron_a9b330e497a5_20260929_065343
importance: 3
confidence: 1
---
# Summary

The web_extract tool failed because the configured Brave Search (Free) backend only supports search and cannot fetch or extract page content. To retrieve NWS forecast data, the web.extract_backend configuration must be changed to one of firecrawl, tavily, keenable, exa, or parallel.

## Facts
- Attempted to extract content from https://forecast.weather.gov/MapClick.php?lat=30.3968&lon=-95.4246
- Error: "Brave Search (Free) is a search-only backend and cannot extract URL content."
- Resolution requires setting web.extract_backend to firecrawl, tavily, keenable, exa, or parallel
- Coordinates 30.3968, -95.4246 correspond to the Conroe, TX area

## Concepts
- web extraction backend configuration
- Brave Search API limitations
- NWS weather forecast retrieval
- tool configuration error

_Importance: 3 · Confidence: 1_
