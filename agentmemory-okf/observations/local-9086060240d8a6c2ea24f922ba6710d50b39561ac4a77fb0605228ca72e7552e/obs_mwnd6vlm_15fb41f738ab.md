---
type: WebFetch
title: Web extraction failed: Brave Search backend is search-only
description: Attempted to extract https://picasita.eu/blogs/xtool/real-maintenance-vs-official-maintenance
resource: agentmemory://observation/obs_mwnd6vlm_15fb41f738ab
tags: ["web content extraction", "backend configuration", "search-only backend limitation", "webfetch"]
timestamp: 2026-11-19T09:45:22.804697+00:00
source: agentmemory
session_id: local-9086060240d8a6c2ea24f922ba6710d50b39561ac4a77fb0605228ca72e7552e
importance: 3
confidence: 1
---
# Summary

An attempt to extract content from a Picasita blog post about real versus official XTool maintenance failed because the configured Brave Search (Free) backend only supports search, not URL content extraction. The error indicates the web.extract_backend setting must be changed to firecrawl, tavily, keenable, exa, or parallel to perform actual page extraction.

## Facts
- Tool: web_extract with char_limit 6000 targeting https://picasita.eu/blogs/xtool/real-maintenance-vs-official-maintenance
- Error: Brave Search (Free) is a search-only backend and cannot extract URL content
- Suggested alternative backends: firecrawl, tavily, keenable, exa, parallel
- Required action: set web.extract_backend to one of the supported extraction backends

## Concepts
- web content extraction
- backend configuration
- search-only backend limitation

## Files
- `https://picasita.eu/blogs/xtool/real-maintenance-vs-official-maintenance`

_Importance: 3 · Confidence: 1_
