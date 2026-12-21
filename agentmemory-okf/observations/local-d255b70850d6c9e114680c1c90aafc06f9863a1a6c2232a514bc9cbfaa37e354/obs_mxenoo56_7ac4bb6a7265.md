---
type: Error
title: Web extraction failed - Brave Search backend is search-only
description: Attempted to extract voip-ms docs.rs SetSMSParams page
resource: agentmemory://observation/obs_mxenoo56_7ac4bb6a7265
tags: ["web extraction backend", "Brave Search limitation", "docs.rs voip-ms API documentation", "URL content extraction", "error"]
timestamp: 2026-12-08T12:08:55.866777+00:00
source: agentmemory
session_id: local-d255b70850d6c9e114680c1c90aafc06f9863a1a6c2232a514bc9cbfaa37e354
importance: 3
confidence: 1
---
# Summary

A web_extract call tried to fetch content from the voip-ms docs.rs SetSMSParams struct page but failed because the configured Brave Search Free backend only supports search operations, not URL content extraction. The error recommends switching to firecrawl, tavily, keenable, exa, or parallel backends to enable content extraction.

## Facts
- Tool: web_extract attempted to extract https://docs.rs/voip-ms/latest/voip_ms/struct.SetSMSParams.html
- Error: Brave Search (Free) backend cannot extract URL content, search-only
- Suggested backends: firecrawl, tavily, keenable, exa, or parallel
- Duration: 43ms, status: error, is_error: true
- Task ID: local-d255b70850d6c9e114680c1c90aafc06f9863a1a6c2232a514bc9cbfaa37e354

## Concepts
- web extraction backend
- Brave Search limitation
- docs.rs voip-ms API documentation
- URL content extraction

## Files
- `https://docs.rs/voip-ms/latest/voip_ms/struct.SetSMSParams.html`

_Importance: 3 · Confidence: 1_
