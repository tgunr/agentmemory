---
type: Error
title: Web extraction failed: Brave backend cannot extract URL content
description: Attempt to fetch https://llm24.net/provider/nousresearch via web_extract returned an error
resource: agentmemory://observation/obs_mt4gzp13_d8b886d45f6f
tags: ["web_extract", "Brave Search backend limitation", "web.extract_backend configuration", "firecrawl, tavily, exa, parallel extraction backends", "error"]
timestamp: 2026-08-22T14:25:01.813803+00:00
source: agentmemory
session_id: 20260822_092259_0a1171
importance: 2
confidence: 1
---
# Summary

A web extraction request for the Nous Research provider page at llm24.net failed because the active search backend (Brave Search Free) cannot return page content. To retrieve that page, the web.extract_backend setting must be changed to a content-extraction-capable backend such as firecrawl, tavily, exa, or parallel.

## Facts
- web_extract call for https://llm24.net/provider/nousresearch failed with success=false
- Error message: "Brave Search (Free) is a search-only backend and cannot extract URL content"
- The configured web extraction backend is Brave Search (Free), which only supports search, not page content extraction
- Supported extraction backends are firecrawl, tavily, exa, or parallel; web.extract_backend must be set to one of these to retry

## Concepts
- web_extract
- Brave Search backend limitation
- web.extract_backend configuration
- firecrawl, tavily, exa, parallel extraction backends

_Importance: 2 · Confidence: 1_
