---
type: CommandRun
title: Web extraction failed due to Brave Search backend limitation
description: Attempted to extract Fireworks AI docs and Twitter page
resource: agentmemory://observation/obs_mt30haev_8debab88ee91
tags: ["web content extraction backend configuration", "Brave Search limitation", "Fireworks AI documentation", "commandrun"]
timestamp: 2026-08-21T13:55:03.027306+00:00
source: agentmemory
session_id: 20260821_082405_638042
importance: 4
confidence: 1
---
# Summary

A web_extract call targeting Fireworks AI documentation and a Fireworks AI Twitter post failed because the active search backend (Brave Search Free) only supports search, not content extraction. The system requires switching to firecrawl, tavily, exa, or parallel to retrieve URL content.

## Facts
- Tool web_extract was called with URLs: https://docs.fireworks.ai/firepass and https://x.com/FireworksAI_HQ/status/2037748623518376118
- Operation failed with error: Brave Search (Free) is a search-only backend and cannot extract URL content
- Required web.extract_backend values: firecrawl, tavily, exa, or parallel
- char_limit was set to 5000

## Concepts
- web content extraction backend configuration
- Brave Search limitation
- Fireworks AI documentation

## Files
- `https://docs.fireworks.ai/firepass`
- `https://x.com/FireworksAI_HQ/status/2037748623518376118`

_Importance: 4 · Confidence: 1_
