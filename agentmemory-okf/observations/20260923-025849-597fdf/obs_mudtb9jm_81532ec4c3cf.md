---
type: Error
title: Web extract failed - Brave Search backend is search-only
description: URL extraction attempted on Babylist registry
resource: agentmemory://observation/obs_mudtb9jm_81532ec4c3cf
tags: ["web content extraction", "search backend configuration", "Brave Search", "URL extraction", "error"]
timestamp: 2026-09-23T07:59:34.929000+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 4
confidence: 1
---
# Summary

An attempt to extract content from a Babylist baby registry URL failed because the configured Brave Search (Free) backend only supports search, not URL content extraction. The error message suggests switching the web.extract_backend setting to firecrawl, tavily, keenable, exa, or parallel to enable URL extraction.

## Facts
- Tool: web_extract
- Target URL: https://my.babylist.com/baby-jessica-myrick-west
- Error: Brave Search (Free) is a search-only backend and cannot extract URL content
- Suggested backends: firecrawl, tavily, keenable, exa, parallel
- Setting to change: web.extract_backend

## Concepts
- web content extraction
- search backend configuration
- Brave Search
- URL extraction

_Importance: 4 · Confidence: 1_
