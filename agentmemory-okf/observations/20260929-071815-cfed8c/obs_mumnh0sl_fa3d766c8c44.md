---
type: Error
title: Amazon URL extraction failed: search-only backend
description: Attempted web_extract on two Amazon URLs with char_limit 3000
resource: agentmemory://observation/obs_mumnh0sl_fa3d766c8c44
tags: ["web_extract", "URL content extraction", "Brave Search free backend", "web.extract_backend configuration", "Amazon product and search pages", "error"]
timestamp: 2026-09-29T12:26:01.409078+00:00
source: agentmemory
session_id: 20260929_071815_cfed8c
importance: 3
confidence: 1
---
# Summary

The web_extract call attempted to retrieve content from an Amazon product page and a related Amazon search results page. It failed before extraction because the active Brave Search backend supports search only. Reconfiguring web.extract_backend to a content-extraction backend is needed to proceed.

## Facts
- web_extract returned success=false because Brave Search (Free) is a search-only backend and cannot extract URL content.
- The configuration error recommends setting web.extract_backend to firecrawl, tavily, keenable, exa, or parallel.
- Requested URLs were https://www.amazon.com/dp/B0F7QV33VN and https://www.amazon.com/s?k=zzlay+push+back+recliner.
- The extraction call used char_limit 3000.

## Concepts
- web_extract
- URL content extraction
- Brave Search free backend
- web.extract_backend configuration
- Amazon product and search pages

_Importance: 3 · Confidence: 1_
