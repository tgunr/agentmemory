---
type: Error
title: Web extraction failed due to backend limitation
description: Attempted to extract documentation from GitHub via web_extract
resource: agentmemory://observation/obs_mufm68bn_0036df9a65b8
tags: ["web scraping backend", "web extraction", "configuration error", "error"]
timestamp: 2026-09-24T14:15:15.103712+00:00
source: agentmemory
session_id: 20260924_091419_9cba88
importance: 3
confidence: 1
---
# Summary

The tool call to extract content from a specific GitHub documentation URL failed. The system requires a different web extraction backend to be configured to read full webpage content.

## Facts
- The current Brave Search (Free) backend is restricted to search results only.
- Brave Search cannot perform full URL content extraction.
- Supported extraction backends are firecrawl, tavily, keenable, exa, or parallel.

## Concepts
- web scraping backend
- web extraction
- configuration error

_Importance: 3 · Confidence: 1_
