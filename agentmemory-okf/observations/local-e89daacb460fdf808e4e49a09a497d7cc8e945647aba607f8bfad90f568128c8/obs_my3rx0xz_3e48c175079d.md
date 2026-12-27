---
type: Error
title: web_extract failed: Brave Search backend cannot extract URL content
description: Attempted to extract https://iplookup.flagfox.net/?ip=143.109.116.20
resource: agentmemory://observation/obs_my3rx0xz_3e48c175079d
tags: ["web extraction backend", "Brave Search", "web.extract_backend configuration", "error"]
timestamp: 2026-12-26T02:01:38.567690+00:00
source: agentmemory
session_id: local-e89daacb460fdf808e4e49a09a497d7cc8e945647aba607f8bfad90f568128c8
importance: 4
confidence: 1
---
# Summary

The web_extract tool attempted to fetch content from an IP lookup URL but failed because the configured backend, Brave Search (Free), only supports search and not URL extraction. The error instructs to set web.extract_backend to one of firecrawl, tavily, keenable, exa, or parallel. This is a configuration limitation rather than a network failure.

## Facts
- Tool: web_extract, status: error, duration: 34ms, is_error: true
- Target URL: https://iplookup.flagfox.net/?ip=143.109.116.20
- Error: Brave Search (Free) is a search-only backend and cannot extract URL content
- Suggested backends: firecrawl, tavily, keenable, exa, parallel

## Concepts
- web extraction backend
- Brave Search
- web.extract_backend configuration

_Importance: 4 · Confidence: 1_
