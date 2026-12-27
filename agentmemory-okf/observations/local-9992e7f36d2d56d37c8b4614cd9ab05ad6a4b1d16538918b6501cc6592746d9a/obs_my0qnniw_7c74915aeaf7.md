---
type: Error
title: web_extract failed: Brave Search backend cannot extract URL content
description: Attempted extraction of NWS points endpoint for Conroe, TX coordinates
resource: agentmemory://observation/obs_my0qnniw_7c74915aeaf7
tags: ["web extraction backend configuration", "NWS weather.gov API", "error"]
timestamp: 2026-12-23T23:03:03.128099+00:00
source: agentmemory
session_id: local-9992e7f36d2d56d37c8b4614cd9ab05ad6a4b1d16538918b6501cc6592746d9a
importance: 3
confidence: 1
---
# Summary

A web_extract call targeting the National Weather Service points API for coordinates near Conroe, Texas failed because the active extract backend (Brave Search Free) only supports search, not content extraction. To retrieve content from this URL, the extract backend must be switched to one of the supported providers (firecrawl, tavily, keenable, exa, or parallel).

## Facts
- Tool web_extract failed with status error after 45ms
- Target URL was https://api.weather.gov/points/30.3119,-95.4561 (NWS points API for lat 30.3119, lon -95.4561)
- Configured backend Brave Search (Free) is search-only and cannot extract URL content
- Suggested alternatives: firecrawl, tavily, keenable, exa, or parallel

## Concepts
- web extraction backend configuration
- NWS weather.gov API

_Importance: 3 · Confidence: 1_
