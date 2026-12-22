---
type: Error
title: web_extract failed: Brave Search backend is search-only
description: Attempted to extract Affinity Studio documentation URLs
resource: agentmemory://observation/obs_mujv1e0o_5af64e1fda8c
tags: ["web scraping", "URL extraction", "Brave Search backend", "error"]
timestamp: 2026-09-27T13:34:30.453782+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 3
confidence: 1
---
# Summary

The web_extract tool failed to extract content from two Affinity Studio documentation URLs because the configured Brave Search (Free) backend only supports search, not URL content extraction. The error message explicitly lists alternative backends (firecrawl, tavily, keenable, exa, parallel) that would enable URL extraction functionality.

## Facts
- web_extract tool called with URLs: https://sdk.affinity.studio/33000/ and https://www.affinity.studio/help/scripting-in-affinity/
- Error: Brave Search (Free) is a search-only backend and cannot extract URL content
- Suggested alternative backends: firecrawl, tavily, keenable, exa, or parallel
- Tool output: success=false

## Concepts
- web scraping
- URL extraction
- Brave Search backend

_Importance: 3 · Confidence: 1_
