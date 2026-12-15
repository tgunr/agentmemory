---
type: Error
title: web_extract failed due to backend limitation
description: Attempted to extract content from a Medium article
resource: agentmemory://observation/obs_mudyf02l_ab60b846b1ec
tags: ["web extraction backend", "scraping limitation", "API configuration", "error"]
timestamp: 2026-09-23T10:22:27.355226+00:00
source: agentmemory
session_id: 20260923_052209_67fdfe
importance: 3
confidence: 1
---
# Summary

An attempt to scrape a Medium article failed because the configured web extraction backend (Brave Search) does not support full page extraction. The user/agent needs to switch to a supported extraction provider to proceed with web content analysis.

## Facts
- The web_extract tool failed because the current backend is Brave Search (Free).
- Brave Search (Free) is restricted to search-only functionality and lacks URL extraction capabilities.
- To enable extraction, web.extract_backend must be configured to firecrawl, tavily, keenable, exa, or parallel.

## Concepts
- web extraction backend
- scraping limitation
- API configuration

_Importance: 3 · Confidence: 1_
