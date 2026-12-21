---
type: Error
title: web_extract failed: Brave Search backend is search-only
description: Attempted to extract https://support.xtool.com/article/2603
resource: agentmemory://observation/obs_mwnio2d2_5e79d83c2553
tags: ["web extraction backend", "Brave Search", "web.extract_backend configuration", "error"]
timestamp: 2026-11-19T12:18:42.803197+00:00
source: agentmemory
session_id: local-68d89dedaa73e303a49f364cef802baa766a2c98d7e9add9c2076b7d28f27555
importance: 3
confidence: 1
---
# Summary

A web_extract call targeting a XTool support article failed because the configured Brave Search (Free) backend only supports search, not URL content extraction. The error message lists alternative backends (firecrawl, tavily, keenable, exa, parallel) that support extraction via the web.extract_backend setting.

## Facts
- Tool: web_extract
- Target URL: https://support.xtool.com/article/2603
- Error: Brave Search (Free) is a search-only backend and cannot extract URL content
- Suggested backends: firecrawl, tavily, keenable, exa, or parallel
- Required config: set web.extract_backend to one of the suggested backends

## Concepts
- web extraction backend
- Brave Search
- web.extract_backend configuration

_Importance: 3 · Confidence: 1_
