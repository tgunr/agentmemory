---
type: Error
title: Web extraction failed: Brave Search backend is search-only
description: web_extract called on three office chair product URLs
resource: agentmemory://observation/obs_mumn8aje_60b5fa67ef44
tags: ["web content extraction", "Brave Search backend limitation", "office chair product pages", "error"]
timestamp: 2026-09-29T12:19:14.135818+00:00
source: agentmemory
session_id: 20260929_071815_cfed8c
importance: 2
confidence: 1
---
# Summary

The web_extract tool was invoked to extract content from three office chair product pages but failed because the configured Brave Search Free backend only supports search, not URL content extraction. The error message recommends switching to firecrawl, tavily, keenable, exa, or parallel backends to perform actual page extraction.

## Facts
- Tool: web_extract with char_limit 6000
- URLs: Amazon OKUP Office Chair Footrest (B0FGHT53DW), Vevor reclining office chair with footrest, Steelcase Revital product page
- Error: Brave Search (Free) is a search-only backend and cannot extract URL content
- Suggested backends: firecrawl, tavily, keenable, exa, parallel

## Concepts
- web content extraction
- Brave Search backend limitation
- office chair product pages

_Importance: 2 · Confidence: 1_
