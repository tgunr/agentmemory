---
type: CommandRun
title: TikTok URL extraction failed due to Brave Search backend limitation
description: execute_code calling hermes_tools.web_extract
resource: agentmemory://observation/obs_mtkdm33f_c6fc0c9aa1d5
tags: ["web content extraction", "backend configuration", "web.extract_backend", "commandrun"]
timestamp: 2026-09-02T17:34:46.823921+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 3
confidence: 1
---
# Summary

Attempted to extract content from a TikTok video URL using web_extract, but the operation failed because the configured backend (Brave Search Free) only supports search, not URL content extraction. The error message explicitly recommends switching web.extract_backend to firecrawl, tavily, keenable, exa, or parallel to enable URL extraction.

## Facts
- Called web_extract with TikTok URL https://www.tiktok.com/@mohs3njohari/video/7677615492986703122 and char_limit=12000
- Returned dict with keys ['success', 'error']; success=False
- Error: 'Brave Search (Free) is a search-only backend and cannot extract URL content'
- Suggested alternative backends: firecrawl, tavily, keenable, exa, or parallel
- Configuration key to change: web.extract_backend

## Concepts
- web content extraction
- backend configuration
- web.extract_backend

## Files
- `hermes_tools`

_Importance: 3 · Confidence: 1_
