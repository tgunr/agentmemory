---
type: Error
title: Web extraction failed due to backend limitation
description: Attempted to extract content from Eufy software update wiki
resource: agentmemory://observation/obs_muh5z1vl_d1bec54b50ef
tags: ["web scraping backend", "tool configuration", "content extraction", "error"]
timestamp: 2026-09-25T16:17:18.653066+00:00
source: agentmemory
session_id: 20260925_111704_b8f754
importance: 3
confidence: 1
---
# Summary

The attempt to scrape documentation from the Eufy wiki failed because the configured Brave Search backend does not support full URL content extraction. The agent needs to change the `web.extract_backend` configuration to proceed with reading the wiki pages.

## Facts
- The tool `web_extract` was called with URLs for Eufy software update documentation.
- The current backend `Brave Search (Free)` is restricted to search-only operations.
- Extraction requires a different backend such as firecrawl, tavily, keenable, exa, or parallel.

## Concepts
- web scraping backend
- tool configuration
- content extraction

_Importance: 3 · Confidence: 1_
