---
type: Error
title: web_extract failed: Brave Search cannot extract URL content
description: Attempted extraction from https://raw.githubusercontent.com/NousResearch/hermes-agent/main/skills/autonomous-ai-agents/hermes-agent/references/projects-and-folders.md
resource: agentmemory://observation/obs_mxyhe8aw_a4f5df81db88
tags: ["web_extract", "Brave Search", "URL content extraction", "web.extract_backend configuration", "error"]
timestamp: 2026-12-22T09:08:14.600213+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 4
confidence: 1
---
# Summary

The web_extract tool attempted to fetch content from a GitHub raw URL but failed because the configured backend (Brave Search Free) only supports search, not content extraction. The error instructs to set web.extract_backend to firecrawl, tavily, keenable, exa, or parallel instead.

## Facts
- Tool: web_extract, duration: 28ms, status: error, is_error: true
- Error: Brave Search (Free) is search-only backend and cannot extract URL content
- Suggested backends: firecrawl, tavily, keenable, exa, or parallel
- Target URL: https://raw.githubusercontent.com/NousResearch/hermes-agent/main/skills/autonomous-ai-agents/hermes-agent/references/projects-and-folders.md
- char_limit: 20000

## Concepts
- web_extract
- Brave Search
- URL content extraction
- web.extract_backend configuration

## Files
- `https://raw.githubusercontent.com/NousResearch/hermes-agent/main/skills/autonomous-ai-agents/hermes-agent/references/projects-and-folders.md`

_Importance: 4 · Confidence: 1_
