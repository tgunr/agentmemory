---
type: Error
title: web_extract tool failure
description: Brave Search backend cannot extract URL content
resource: agentmemory://observation/obs_mx791jwm_b3c95ec0352b
tags: ["web scraping", "backend configuration", "content extraction", "error"]
timestamp: 2026-12-03T07:44:39.430425+00:00
source: agentmemory
session_id: local-c1e8f50e29a1782d84f0d771d543bfd57c12c247955159819c2c073954b0117c
importance: 5
confidence: 1
---
# Summary

An attempt to scrape a URL using the web_extract tool resulted in an error because the current Brave Search backend does not support content extraction. The system needs a reconfiguration of the extraction backend to proceed with web scraping tasks.

## Facts
- The web_extract tool failed when attempting to extract content from https://subq.ai/pricing
- Brave Search (Free) is restricted to search-only operations
- Resolution requires setting web.extract_backend to firecrawl, tavily, keenable, exa, or parallel

## Concepts
- web scraping
- backend configuration
- content extraction

_Importance: 5 · Confidence: 1_
