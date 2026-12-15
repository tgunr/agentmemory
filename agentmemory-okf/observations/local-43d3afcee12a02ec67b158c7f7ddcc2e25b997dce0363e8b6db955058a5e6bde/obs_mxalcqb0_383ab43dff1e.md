---
type: Error
title: web_extract tool failure
description: Brave Search backend limitation
resource: agentmemory://observation/obs_mxalcqb0_383ab43dff1e
tags: ["web scraping", "backend configuration", "web_extract", "error"]
timestamp: 2026-12-05T15:52:34.860720+00:00
source: agentmemory
session_id: local-43d3afcee12a02ec67b158c7f7ddcc2e25b997dce0363e8b6db955058a5e6bde
importance: 5
confidence: 1
---
# Summary

An attempt to extract text content from specific URLs via the web_extract tool failed. The tool is currently configured with a search-only backend that does not support scraping/extraction functionality.

## Facts
- The web_extract tool failed because the current Brave Search (Free) backend only supports searching, not content extraction.
- Required backends for URL extraction are firecrawl, tavily, keenable, exa, or parallel.
- Attempted to extract content from https://thelaserworkshop.com/laser-settings/machine/xtool-p3 and https://eolasprints.com/en-us/blogs/laser-cutting-engraving/xtool-laser-settings-guide-power-speed-materials

## Concepts
- web scraping
- backend configuration
- web_extract

_Importance: 5 · Confidence: 1_
