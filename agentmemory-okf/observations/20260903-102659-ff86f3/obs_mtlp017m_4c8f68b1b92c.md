---
type: Error
title: Web extraction failed: Brave Search backend is search-only
description: web_extract on kilo.ai docs URLs
resource: agentmemory://observation/obs_mtlp017m_4c8f68b1b92c
tags: ["web extraction", "backend configuration", "Brave Search", "API documentation", "error"]
timestamp: 2026-09-03T15:41:19.518393+00:00
source: agentmemory
session_id: 20260903_102659_ff86f3
importance: 4
confidence: 1
---
# Summary

The web_extract tool failed to extract content from two kilo.ai documentation URLs because the configured Brave Search (Free) backend is search-only and does not support URL content extraction. The error message explicitly recommends changing web.extract_backend to firecrawl, tavily, keenable, exa, or parallel to enable content extraction.

## Facts
- Tool: web_extract
- URLs attempted: https://kilo.ai/docs/gateway/usage-and-billing, https://kilo.ai/docs/gateway/api-reference
- Error: Brave Search (Free) is a search-only backend and cannot extract URL content
- Suggested backends: firecrawl, tavily, keenable, exa, parallel
- Configuration required: set web.extract_backend to one of the suggested backends

## Concepts
- web extraction
- backend configuration
- Brave Search
- API documentation

_Importance: 4 · Confidence: 1_
