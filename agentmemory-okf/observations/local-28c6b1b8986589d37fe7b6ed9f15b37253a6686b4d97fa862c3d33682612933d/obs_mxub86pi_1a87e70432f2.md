---
type: Error
title: Web extraction failed on Brave Search backend
description: Four PopClip dev documentation URLs could not be fetched
resource: agentmemory://observation/obs_mxub86pi_1a87e70432f2
tags: ["web extraction", "PopClip", "Brave Search backend", "error"]
timestamp: 2026-12-19T11:04:30.198713+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 3
confidence: 1
---
# Summary

The web_extract call attempted to retrieve content from four PopClip developer documentation pages but failed because the configured Brave Search (Free) backend only supports search, not URL content extraction. To proceed, switch the extract backend to one of firecrawl, tavily, keenable, exa, or parallel.

## Facts
- web_extract failed because Brave Search (Free) is a search-only backend and cannot extract URL content
- Attempted URLs: https://www.popclip.app/dev/shell-script-actions, https://www.popclip.app/dev/script-variables, https://www.popclip.app/dev/config, https://www.popclip.app/dev/options
- Call duration was 67 ms
- Resolution: set web.extract_backend to firecrawl, tavily, keenable, exa, or parallel

## Concepts
- web extraction
- PopClip
- Brave Search backend

_Importance: 3 · Confidence: 1_
