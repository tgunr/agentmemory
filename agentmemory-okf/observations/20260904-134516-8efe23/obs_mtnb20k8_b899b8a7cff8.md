---
type: Error
title: web_extract failed on YouTube URL
description: Attempted to extract https://www.youtube.com/watch?v=F1TSDk1p5X4
resource: agentmemory://observation/obs_mtnb20k8_b899b8a7cff8
tags: ["web content extraction", "web.extract_backend configuration", "Brave Search", "error"]
timestamp: 2026-09-04T18:46:29.719153+00:00
source: agentmemory
session_id: 20260904_134516_8efe23
importance: 2
confidence: 1
---
# Summary

The web_extract tool was called on a YouTube video URL but failed because the configured backend (Brave Search Free) only supports search, not URL content extraction. The error message recommends switching to firecrawl, tavily, keenable, exa, or parallel to enable actual page extraction.

## Facts
- Tool: web_extract
- Target URL: https://www.youtube.com/watch?v=F1TSDk1p5X4
- Error: Brave Search (Free) is a search-only backend and cannot extract URL content
- Suggested backends: firecrawl, tavily, keenable, exa, parallel

## Concepts
- web content extraction
- web.extract_backend configuration
- Brave Search

_Importance: 2 · Confidence: 1_
