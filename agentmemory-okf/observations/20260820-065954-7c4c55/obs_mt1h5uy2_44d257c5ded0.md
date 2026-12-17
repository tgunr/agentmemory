---
type: Error
title: Web extraction failed due to backend limitation
description: Attempted to extract content from multiple GitHub repositories
resource: agentmemory://observation/obs_mt1h5uy2_44d257c5ded0
tags: ["web scraping", "backend configuration", "content extraction", "error"]
timestamp: 2026-08-20T12:06:30.886956+00:00
source: agentmemory
session_id: 20260820_065954_7c4c55
importance: 3
confidence: 1
---
# Summary

An attempt was made to scrape several GitHub repositories related to "OpenWarp" to gather information. The operation failed because the current search backend does not support full URL content extraction.

## Facts
- The web_extract tool failed to process the provided URLs
- Brave Search (Free) is limited to search-only functionality and cannot perform content extraction
- Error requires switching web.extract_backend to firecrawl, tavily, exa, or parallel

## Concepts
- web scraping
- backend configuration
- content extraction

_Importance: 3 · Confidence: 1_
