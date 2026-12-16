---
type: Error
title: web_extract tool failure
description: Attempt to extract content from xtool support URLs
resource: agentmemory://observation/obs_mxaqzb1w_6da0c04313d5
tags: ["web scraping", "backend configuration", "extraction backend", "error"]
timestamp: 2026-12-05T18:30:06.260418+00:00
source: agentmemory
session_id: local-5d2e621e09291e5a364da1afc5c4d5097585fc7910b4a2c716b7bc8150d1bc8e
importance: 4
confidence: 1
---
# Summary

The web_extract tool failed because the configured Brave Search (Free) backend only supports search queries and cannot scrape or extract content from specific URLs. To resolve this, the web.extract_backend configuration must be changed to a supported provider like firecrawl, tavily, keenable, exa, or parallel.

## Facts
- Brave Search (Free) is configured as the search backend
- The current backend does not support URL content extraction
- Target URLs: https://support.xtool.com/article/2747, https://support.xtool.com/article/2629, https://support.xtool.com/article/2563

## Concepts
- web scraping
- backend configuration
- extraction backend

_Importance: 4 · Confidence: 1_
