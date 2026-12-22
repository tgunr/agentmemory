---
type: Error
title: web_extract failed: Brave Search backend cannot extract URL content
description: Attempted to extract https://www.popclip.app/dev/all.md
resource: agentmemory://observation/obs_mxuefnta_d1a66f627cb6
tags: ["web extraction", "web.extract_backend configuration", "Brave Search backend limitation", "error"]
timestamp: 2026-12-19T12:34:17.806058+00:00
source: agentmemory
session_id: local-47860c1ef7c7ccac4f84a5f1cb30703a83f01900df40262eafef7fc3d099c3ad
importance: 4
confidence: 1
---
# Summary

The web_extract tool returned an error because the configured Brave Search (Free) backend only supports search, not URL content extraction. The user must switch web.extract_backend to firecrawl, tavily, keenable, exa, or parallel to extract page content from the Popclip developer documentation.

## Facts
- Tool: web_extract with char_limit 60000 targeting https://www.popclip.app/dev/all.md
- Error: Brave Search (Free) is search-only and cannot extract URL content
- Required backends: firecrawl, tavily, keenable, exa, or parallel
- Task ID: 95b237b5-d313-4eeb-abc6-383bc93ac0d7, duration: 117ms

## Concepts
- web extraction
- web.extract_backend configuration
- Brave Search backend limitation

_Importance: 4 · Confidence: 1_
