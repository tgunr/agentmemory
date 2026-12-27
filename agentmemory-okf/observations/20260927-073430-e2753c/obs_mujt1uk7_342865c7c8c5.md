---
type: Error
title: web_extract failed: Brave Search backend is search-only
description: Attempted to extract docs from kilo.ai
resource: agentmemory://observation/obs_mujt1uk7_342865c7c8c5
tags: ["web extraction backend configuration", "Brave Search limitations", "error"]
timestamp: 2026-09-27T12:38:52.660946+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 4
confidence: 1
---
# Summary

The web_extract call failed because the configured backend (Brave Search Free) only supports search, not URL content extraction. To fetch the kilo.ai documentation pages, the extract backend must be switched to one of the supported providers: firecrawl, tavily, keenable, exa, or parallel.

## Facts
- Tool: web_extract attempted on 2 URLs (kilo.ai docs on context condensing and model selection)
- Error: Brave Search (Free) is a search-only backend and cannot extract URL content
- Suggested backends: firecrawl, tavily, keenable, exa, or parallel
- web.extract_backend configuration needs to be changed to enable URL content extraction

## Concepts
- web extraction backend configuration
- Brave Search limitations

_Importance: 4 · Confidence: 1_
