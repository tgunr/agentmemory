---
type: CommandRun
title: Web extraction failed for Folivora trigger definitions docs
description: post_tool_call hook for web_extract on https://docs.folivora.ai/docs/json/trigger-definitions
resource: agentmemory://observation/obs_mtmybzfz_3c19a9dce075
tags: ["web content extraction", "Brave Search backend limitation", "Folivora trigger definitions", "web.extract_backend configuration", "commandrun"]
timestamp: 2026-09-04T12:50:19.820533+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 2
confidence: 1
---
# Summary

Attempted to extract content from the Folivora trigger definitions documentation, but the extraction failed because the configured Brave Search Free backend only supports search, not URL content extraction. The error message lists alternative extraction backends that can be configured via web.extract_backend.

## Facts
- Tool: web_extract with char_limit 15000 targeting https://docs.folivora.ai/docs/json/trigger-definitions
- Error: Brave Search (Free) backend is search-only and cannot extract URL content
- Suggested alternative backends: firecrawl, tavily, keenable, exa, parallel
- Timestamp: 2026-09-04T12:50:19.820533+00:00

## Concepts
- web content extraction
- Brave Search backend limitation
- Folivora trigger definitions
- web.extract_backend configuration

## Files
- `https://docs.folivora.ai/docs/json/trigger-definitions`

_Importance: 2 · Confidence: 1_
