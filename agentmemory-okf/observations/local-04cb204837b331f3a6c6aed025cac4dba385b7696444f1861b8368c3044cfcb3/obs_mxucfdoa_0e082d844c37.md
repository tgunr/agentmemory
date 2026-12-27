---
type: Error
title: web_extract failed: Brave Search backend is search-only
description: Attempted to extract two PopClip dev documentation URLs
resource: agentmemory://observation/obs_mxucfdoa_0e082d844c37
tags: ["web extraction backend limitation", "PopClip JavaScript actions", "error"]
timestamp: 2026-12-19T11:38:05.434152+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 4
confidence: 1
---
# Summary

The agent attempted to extract content from two PopClip developer documentation pages (js-environment and js-actions) but the configured web backend (Brave Search Free) only supports search, not content extraction. To retrieve these pages, the extract backend must be switched to one that supports URL extraction such as firecrawl, tavily, keenable, exa, or parallel.

## Facts
- Tool: web_extract
- URLs attempted: https://www.popclip.app/dev/js-environment and https://www.popclip.app/dev/js-actions
- Error: Brave Search (Free) is a search-only backend and cannot extract URL content
- Resolution: Set web.extract_backend to firecrawl, tavily, keenable, exa, or parallel
- Duration: 27ms

## Concepts
- web extraction backend limitation
- PopClip JavaScript actions

_Importance: 4 · Confidence: 1_
