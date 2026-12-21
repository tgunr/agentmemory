---
type: Error
title: Web extraction failed: Brave Search backend cannot extract URL content
description: Attempted to extract https://docs.folivora.ai/docs/json/trigger-definitions via web_extract
resource: agentmemory://observation/obs_mtm184lg_c54c5e2f1263
tags: ["web content extraction", "search backend vs extraction backend", "web.extract_backend configuration", "error"]
timestamp: 2026-09-03T21:23:32.544170+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 3
confidence: 1
---
# Summary

A web_extract call targeting the Folivora trigger-definitions documentation failed because the configured Brave Search (Free) backend only supports search, not URL content extraction. The error instructs to set web.extract_backend to firecrawl, tavily, keenable, exa, or parallel to enable actual page extraction.

## Facts
- Tool: web_extract
- URL attempted: https://docs.folivora.ai/docs/json/trigger-definitions
- Error: Brave Search (Free) is a search-only backend and cannot extract URL content
- Suggested backends: firecrawl, tavily, keenable, exa, or parallel
- Required config: web.extract_backend must be set to one of the suggested backends

## Concepts
- web content extraction
- search backend vs extraction backend
- web.extract_backend configuration

## Files
- `https://docs.folivora.ai/docs/json/trigger-definitions`

_Importance: 3 · Confidence: 1_
