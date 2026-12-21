---
type: WebFetch
title: Web extraction failed: Brave Search backend is search-only
description: Attempted to extract https://docs.folivora.ai/docs/ai-assistants/overview
resource: agentmemory://observation/obs_mwcmny37_e047cbce87b7
tags: ["web content extraction", "web.extract_backend configuration", "Brave Search backend limitation", "webfetch"]
timestamp: 2026-11-11T21:25:07.789989+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 3
confidence: 1
---
# Summary

The web_extract tool tried to pull content from a Folivora AI documentation page but failed because the active backend (Brave Search Free) supports search only, not URL extraction. The error message lists alternative backends capable of content extraction and indicates the web.extract_backend setting must be changed.

## Facts
- Tool: web_extract
- Target URL: https://docs.folivora.ai/docs/ai-assistants/overview
- Configured backend: Brave Search (Free)
- Error: Brave Search (Free) is a search-only backend and cannot extract URL content
- Suggested backends: firecrawl, tavily, keenable, exa, parallel
- Required action: Set web.extract_backend to one of the suggested backends

## Concepts
- web content extraction
- web.extract_backend configuration
- Brave Search backend limitation

_Importance: 3 · Confidence: 1_
