---
type: Error
title: Web extraction failed due to backend limitation
description: Attempted to extract content from support.xtool.com/article/2849
resource: agentmemory://observation/obs_mwnd5h39_6b3c4da0c698
tags: ["web extraction backend", "API configuration", "error"]
timestamp: 2026-11-19T09:44:17.346671+00:00
source: agentmemory
session_id: local-9086060240d8a6c2ea24f922ba6710d50b39561ac4a77fb0605228ca72e7552e
importance: 3
confidence: 1
---
# Summary

An attempt to scrape a support article failed because the current web extraction configuration uses a search-only backend. To resolve this, the `web.extract_backend` setting must be updated to a content-capable provider.

## Facts
- The tool `web_extract` failed using the Brave Search (Free) backend.
- Brave Search (Free) is limited to search functionality and does not support URL content extraction.
- Supported extraction backends are firecrawl, tavily, keenable, exa, or parallel.

## Concepts
- web extraction backend
- API configuration

_Importance: 3 · Confidence: 1_
