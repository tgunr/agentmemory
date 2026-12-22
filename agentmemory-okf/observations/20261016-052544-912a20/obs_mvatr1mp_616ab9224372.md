---
type: Error
title: Web extract failed: Brave Search backend cannot extract URLs
description: web_extract tool attempted two Kilo.ai desktop URLs
resource: agentmemory://observation/obs_mvatr1mp_616ab9224372
tags: ["web extraction", "Brave Search backend", "web.extract_backend configuration", "error"]
timestamp: 2026-10-16T10:28:14.973511+00:00
source: agentmemory
session_id: 20261016_052544_912a20
importance: 5
confidence: 1
---
# Summary

The web_extract tool was called to retrieve content from two Kilo.ai desktop-related URLs, but the request failed because the configured Brave Search (Free) backend only supports search operations, not URL content extraction. The system indicates that web.extract_backend must be changed to firecrawl, tavily, keenable, exa, or parallel to enable page extraction.

## Facts
- Tool: web_extract
- URLs attempted: https://kilo.ai/docs/desktop/installation, https://blog.kilo.ai/p/desktop
- Error: Brave Search (Free) is search-only and cannot extract URL content
- Suggested backends: firecrawl, tavily, keenable, exa, parallel
- Action required: set web.extract_backend to one of the supported extraction backends

## Concepts
- web extraction
- Brave Search backend
- web.extract_backend configuration

_Importance: 5 · Confidence: 1_
