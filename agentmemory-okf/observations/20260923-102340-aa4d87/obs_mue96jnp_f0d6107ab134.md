---
type: Error
title: web_extract tool failure
description: Attempted to extract content from Medium URL
resource: agentmemory://observation/obs_mue96jnp_f0d6107ab134
tags: ["web scraping", "backend configuration", "web extraction", "error"]
timestamp: 2026-09-23T15:23:48.610159+00:00
source: agentmemory
session_id: 20260923_102340_aa4d87
importance: 3
confidence: 1
---
# Summary

The attempt to scrape a Medium article failed because the configured web extraction backend (Brave Search) does not support full URL content extraction. The tool is limited to search results unless the backend configuration is updated.

## Facts
- The web_extract tool failed to retrieve content from https://medium.com/@n913239/apple-ships-a-claude-md-91-lines-not-one-wasted-what-about-yours-e925cfb65448
- The current backend, Brave Search (Free), is restricted to search functionality only
- Extraction requires switching web.extract_backend to firecrawl, tavily, keenable, exa, or parallel

## Concepts
- web scraping
- backend configuration
- web extraction

_Importance: 3 · Confidence: 1_
