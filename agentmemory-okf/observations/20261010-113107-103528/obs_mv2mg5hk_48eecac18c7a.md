---
type: Error
title: Web extraction failed due to backend limitation
description: Attempted to extract content from multibuild.io URLs
resource: agentmemory://observation/obs_mv2mg5hk_48eecac18c7a
tags: ["web scraping backend", "tool configuration", "error"]
timestamp: 2026-10-10T16:41:40.037319+00:00
source: agentmemory
session_id: 20261010_113107_103528
importance: 3
confidence: 1
---
# Summary

The attempt to fetch documentation and dashboard content from multibuild.io failed because the active web extraction backend does not support direct URL scraping. A configuration change is required to enable full web content extraction.

## Facts
- The web_extract tool failed to process the requested URLs
- The current backend is Brave Search (Free), which is restricted to search-only functionality
- Extraction requires switching the web.extract_backend to firecrawl, tavily, keenable, exa, or parallel

## Concepts
- web scraping backend
- tool configuration

_Importance: 3 · Confidence: 1_
