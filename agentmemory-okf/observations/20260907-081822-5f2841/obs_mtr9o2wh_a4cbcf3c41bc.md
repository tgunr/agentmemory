---
type: Error
title: Web extraction failed
description: Attempted to extract content from weather.gov via Brave Search
resource: agentmemory://observation/obs_mtr9o2wh_a4cbcf3c41bc
tags: ["web scraping limitations", "backend configuration", "error"]
timestamp: 2026-09-07T13:18:44.649746+00:00
source: agentmemory
session_id: 20260907_081822_5f2841
importance: 2
confidence: 0.9
---
# Summary

An attempt to fetch historical weather data from a specific URL failed. The current web extraction backend (Brave Search) does not support full URL content extraction, only search results.

## Facts
- The web_extract tool failed because the Brave Search backend is restricted to search queries only.
- Error message: "Brave Search (Free) is a search-only backend and cannot extract URL content."

## Concepts
- web scraping limitations
- backend configuration

_Importance: 2 · Confidence: 0.9_
