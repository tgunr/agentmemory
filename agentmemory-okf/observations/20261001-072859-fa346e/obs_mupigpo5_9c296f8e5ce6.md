---
type: Error
title: web_extract failed: Brave Search backend is search-only
description: Attempted to extract PrusaSlicer Plugin API markdown from GitHub raw URL
resource: agentmemory://observation/obs_mupigpo5_9c296f8e5ce6
tags: ["web content extraction", "PrusaSlicer Plugin API", "backend configuration", "URL scraping", "error"]
timestamp: 2026-10-01T12:29:07.443066+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 3
confidence: 1
---
# Summary

The web_extract tool attempted to fetch the PrusaSlicer Plugin API documentation from a raw GitHub URL but failed because the currently configured backend (Brave Search Free) only supports search operations, not URL content extraction. The error explicitly lists alternative backends capable of content extraction, indicating a configuration change is needed to retrieve the documentation.

## Facts
- Tool: web_extract with char_limit 20000
- Target URL: https://raw.githubusercontent.com/prusa3d/PrusaSlicer/master/doc/Plugin_API.md
- Error: Brave Search (Free) cannot extract URL content; it is search-only
- Suggested backends: firecrawl, tavily, keenable, exa, parallel
- Required config change: set web.extract_backend to one of the supported extraction backends

## Concepts
- web content extraction
- PrusaSlicer Plugin API
- backend configuration
- URL scraping

_Importance: 3 · Confidence: 1_
