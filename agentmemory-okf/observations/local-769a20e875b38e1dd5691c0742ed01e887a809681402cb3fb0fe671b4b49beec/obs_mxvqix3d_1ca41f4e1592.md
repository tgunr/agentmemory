---
type: Error
title: web_extract failed: Brave Search backend is search-only
description: Attempted to extract macos-disk-cleaner skill pages from clawhub.ai and skills.sh
resource: agentmemory://observation/obs_mxvqix3d_1ca41f4e1592
tags: ["web content extraction", "URL extraction backend", "Brave Search", "macos-disk-cleaner", "error"]
timestamp: 2026-12-20T11:00:31.367328+00:00
source: agentmemory
session_id: local-769a20e875b38e1dd5691c0742ed01e887a809681402cb3fb0fe671b4b49beec
importance: 3
confidence: 1
---
# Summary

The web_extract tool failed because the active backend, Brave Search (Free), only supports search operations and cannot extract page content. Two URLs for a macos-disk-cleaner skill could not be retrieved. The system indicates the extract backend must be changed to firecrawl, tavily, keenable, exa, or parallel to perform URL extraction.

## Facts
- Tool: web_extract with URLs https://clawhub.ai/wusuiling-if/skills/macos-disk-cleaner and https://www.skills.sh/wusuiling-if/macos-disk-cleaner
- Error: Brave Search (Free) is a search-only backend and cannot extract URL content
- Required: set web.extract_backend to firecrawl, tavily, keenable, exa, or parallel
- Operation returned success: false

## Concepts
- web content extraction
- URL extraction backend
- Brave Search
- macos-disk-cleaner

_Importance: 3 · Confidence: 1_
