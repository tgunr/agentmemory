---
type: Error
title: web_extract failure: backend restriction
description: Attempted to use Brave Search for URL extraction
resource: agentmemory://observation/obs_muttwdel_8b48ff31fe01
tags: ["web scraping backend", "API configuration", "error"]
timestamp: 2026-10-04T13:00:18.522357+00:00
source: agentmemory
session_id: cron_a9b330e497a5_20261004_080010
importance: 3
confidence: 0.9
---
# Summary

The attempt to fetch weather data from wttr.in failed because the current web extraction backend does not support content scraping. The system needs to switch to a compatible scraping backend to proceed with URL content extraction.

## Facts
- The tool web_extract failed because Brave Search (Free) is limited to search-only functionality.
- URL extraction requires a different backend such as firecrawl, tavily, keenable, exa, or parallel.

## Concepts
- web scraping backend
- API configuration

_Importance: 3 · Confidence: 0.9_
