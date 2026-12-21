---
type: Error
title: Web extract failed: Brave Search backend cannot extract URL content
description: Attempted to fetch Abacus AI API reference and DLT context pages via web_extract
resource: agentmemory://observation/obs_mthhh8jj_6c1a1b31685f
tags: ["web_extract tool configuration", "Brave Search free backend limitation", "web.extract_backend setting", "API documentation retrieval", "error"]
timestamp: 2026-08-31T16:59:40.540172+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 3
confidence: 1
---
# Summary

A web_extract request targeting Abacus AI's API reference and DLT context documentation failed because the configured search backend is search-only and cannot return page content. No data was retrieved; switching the extract backend to one of the supported extraction services is needed to get this content.

## Facts
- web_extract was called with two URLs: https://abacus.ai/help/api/ref and https://dlthub.com/context/source/abacus-ai
- The call failed with an error: Brave Search (Free) is a search-only backend and cannot extract URL content.
- Recommended workaround: set web.extract_backend to firecrawl, tavily, exa, or parallel.

## Concepts
- web_extract tool configuration
- Brave Search free backend limitation
- web.extract_backend setting
- API documentation retrieval

## Files
- `https://abacus.ai/help/api/ref`
- `https://dlthub.com/context/source/abacus-ai`

_Importance: 3 · Confidence: 1_
