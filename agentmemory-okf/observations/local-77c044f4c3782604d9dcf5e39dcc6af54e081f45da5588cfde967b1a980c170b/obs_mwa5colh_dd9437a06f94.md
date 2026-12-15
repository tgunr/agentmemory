---
type: Error
title: web_extract failed: backend limitation
description: Attempt to extract content from GitKraken documentation
resource: agentmemory://observation/obs_mwa5colh_dd9437a06f94
tags: ["web scraping backend configuration", "search engine limitations", "error"]
timestamp: 2026-11-10T03:44:56.449296+00:00
source: agentmemory
session_id: local-77c044f4c3782604d9dcf5e39dcc6af54e081f45da5588cfde967b1a980c170b
importance: 3
confidence: 1
---
# Summary

The attempt to scrape GitKraken submodule documentation failed because the configured search backend does not support URL extraction. To fix this, the web.extract_backend setting must be updated to a compatible provider.

## Facts
- The current Brave Search backend is restricted to search-only functionality.
- Content extraction requires a different backend configuration.
- Required backends for extraction: firecrawl, tavily, keenable, exa, or parallel.

## Concepts
- web scraping backend configuration
- search engine limitations

_Importance: 3 · Confidence: 1_
