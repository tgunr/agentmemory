---
type: Error
title: URL extraction failed: Brave Search backend cannot extract content
description: web_extract on three Kilo AI blog/docs URLs failed due to backend limitation
resource: agentmemory://observation/obs_mul73ytd_f0a100454b6c
tags: ["web extraction", "backend configuration", "Brave Search limitation", "firecrawl/tavily/exa backends", "auto model selection", "error"]
timestamp: 2026-09-28T12:00:12.285621+00:00
source: agentmemory
session_id: 20260928_065934_a495fd
importance: 3
confidence: 1
---
# Summary

The web_extract call targeting three Kilo AI pages (two blog posts about Jevons paradox/AI models and a router, plus the auto model selection docs) failed because the configured Brave Search Free backend only supports search, not URL content extraction. To resolve, a dedicated extraction backend must be configured via web.extract_backend.

## Facts
- Attempted extraction of three URLs: https://blog.kilo.ai/p/jev-jevons-and-the-ai-model-that, https://blog.kilo.ai/p/the-router-inside, and https://kilo.ai/docs/features/auto-model-selection
- Error: "Brave Search (Free) is a search-only backend and cannot extract URL content."
- Fix requires setting web.extract_backend to one of: firecrawl, tavily, keenable, exa, or parallel
- No content was retrieved from any of the three URLs

## Concepts
- web extraction
- backend configuration
- Brave Search limitation
- firecrawl/tavily/exa backends
- auto model selection

_Importance: 3 · Confidence: 1_
