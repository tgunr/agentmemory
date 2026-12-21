---
type: WebFetch
title: Web content extraction failed due to Brave Search backend limitation
description: Attempted to extract kilo.ai pricing and inference pages
resource: agentmemory://observation/obs_mt2ze3wq_95f6a3d3b363
tags: ["web content extraction", "Brave Search", "firecrawl", "tavily", "exa", "parallel", "webfetch"]
timestamp: 2026-08-21T13:24:35.015332+00:00
source: agentmemory
session_id: 20260821_082405_638042
importance: 4
confidence: 1
---
# Summary

Attempted to extract content from kilo.ai pricing and inference pages using web_extract, but the operation failed because the configured backend (Brave Search Free) only supports search, not content extraction. The error message explicitly recommends switching to firecrawl, tavily, exa, or parallel backend to enable URL content extraction.

## Facts
- Tool used: web_extract
- URLs attempted: https://kilo.ai/pricing, https://kilo.ai/inference
- Error: Brave Search (Free) is a search-only backend and cannot extract URL content
- Suggested backends: firecrawl, tavily, exa, or parallel
- Configuration required: set web.extract_backend to one of the suggested backends

## Concepts
- web content extraction
- Brave Search
- firecrawl
- tavily
- exa
- parallel

_Importance: 4 · Confidence: 1_
