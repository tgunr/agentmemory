---
type: Error
title: Web extraction failed due to backend limitation
description: Attempt to extract content from carltoncrafted.com/designs/
resource: agentmemory://observation/obs_mxnpvgj9_f8a66c1b882b
tags: ["web scraping backend", "content extraction", "Brave Search API", "error"]
timestamp: 2026-12-14T20:20:07.413750+00:00
source: agentmemory
session_id: local-9d57f1b765c43166eee339ceb404f3a77e02ad98ca3adbb02aca447f2e27fd7c
importance: 5
confidence: 1
---
# Summary

The agent attempted to use the web_extract tool on a specific URL, but the current Brave Search backend does not support content extraction. The operation failed with a configuration error indicating a need for a different extraction backend.

## Facts
- Tool 'web_extract' failed because Brave Search (Free) is limited to search only
- Brave Search cannot extract URL content
- Required action: Change 'web.extract_backend' to firecrawl, tavily, keenable, exa, or parallel

## Concepts
- web scraping backend
- content extraction
- Brave Search API

_Importance: 5 · Confidence: 1_
