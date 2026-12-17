---
type: Error
title: web_extract tool failed due to backend limitation
description: Attempted to scrape Multibuild documentation via execute_code
resource: agentmemory://observation/obs_mv2mhbg1_5779be8411c7
tags: ["web scraping", "tool configuration", "backend provider", "error"]
timestamp: 2026-10-10T16:42:34.414587+00:00
source: agentmemory
session_id: 20261010_113107_103528
importance: 5
confidence: 1
---
# Summary

The attempt to extract content from Multibuild documentation failed because the active Brave Search backend does not support full page extraction. A backend change to firecrawl, tavily, or another supported service is required to proceed with web scraping.

## Facts
- The web_extract tool was called with four Multibuild URLs.
- Brave Search (Free) is currently configured as the backend.
- Brave Search (Free) is a search-only backend and lacks URL content extraction capabilities.
- Supported extraction backends include firecrawl, tavily, keenable, exa, or parallel.

## Concepts
- web scraping
- tool configuration
- backend provider

_Importance: 5 · Confidence: 1_
