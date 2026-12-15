---
type: Error
title: web_extract failure due to backend limitation
description: Attempted to extract content from Snopes and FactCheck.org
resource: agentmemory://observation/obs_mw5f2crj_087b9fcf4825
tags: ["web scraping backend", "API configuration", "content extraction", "error"]
timestamp: 2026-11-06T20:17:59.835152+00:00
source: agentmemory
session_id: 20261106_141744_a4db58
importance: 3
confidence: 1
---
# Summary

The agent attempted to use web_extract to fetch content from two fact-checking websites, but the operation failed because the current Brave Search backend does not support content extraction. A configuration change to the web.extract_backend is required to resolve this.

## Facts
- The tool web_extract failed for the provided URLs.
- Brave Search (Free) is limited to search-only functionality and cannot perform URL extraction.
- Extraction requires a different backend such as firecrawl, tavily, keenable, exa, or parallel.

## Concepts
- web scraping backend
- API configuration
- content extraction

_Importance: 3 · Confidence: 1_
