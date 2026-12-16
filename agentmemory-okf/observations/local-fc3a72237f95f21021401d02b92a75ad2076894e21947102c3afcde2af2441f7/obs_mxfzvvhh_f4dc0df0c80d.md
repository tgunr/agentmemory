---
type: Error
title: web_extract failed due to backend limitation
description: Brave Search (Free) cannot perform URL content extraction
resource: agentmemory://observation/obs_mxfzvvhh_f4dc0df0c80d
tags: ["web extraction backend", "Brave Search API", "web scraping configuration", "error"]
timestamp: 2026-12-09T10:38:13.541940+00:00
source: agentmemory
session_id: local-fc3a72237f95f21021401d02b92a75ad2076894e21947102c3afcde2af2441f7
importance: 5
confidence: 1
---
# Summary

An attempt to extract content from specific forum URLs failed because the current Brave Search backend does not support extraction. The system requires a different extraction backend to be configured to process URL content.

## Facts
- The tool call to web_extract with URLs from forum.3dconnexion.com failed.
- Brave Search (Free) is restricted to search-only functionality.
- Required fix: Change web.extract_backend to firecrawl, tavily, keenable, exa, or parallel.

## Concepts
- web extraction backend
- Brave Search API
- web scraping configuration

_Importance: 5 · Confidence: 1_
