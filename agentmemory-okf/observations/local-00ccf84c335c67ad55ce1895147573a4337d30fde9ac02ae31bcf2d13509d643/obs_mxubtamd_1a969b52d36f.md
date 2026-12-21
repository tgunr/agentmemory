---
type: Error
title: web_extract failed: Brave Search backend cannot extract URL content
description: Popclip documentation URLs attempted but extraction backend is search-only
resource: agentmemory://observation/obs_mxubtamd_1a969b52d36f
tags: ["web content extraction backend configuration", "Brave Search API limitations", "Popclip developer documentation", "error"]
timestamp: 2026-12-19T11:20:55.045488+00:00
source: agentmemory
session_id: local-00ccf84c335c67ad55ce1895147573a4337d30fde9ac02ae31bcf2d13509d643
importance: 5
confidence: 1
---
# Summary

A web_extract call targeting five Popclip developer documentation URLs failed because the configured Brave Search (Free) backend is search-only and does not support URL content extraction. The error instructs to switch web.extract_backend to firecrawl, tavily, keenable, exa, or parallel. No content was retrieved.

## Facts
- Tool: web_extract
- Error: Brave Search (Free) is a search-only backend and cannot extract URL content
- Suggested backends: firecrawl, tavily, keenable, exa, parallel
- Attempted URLs: https://www.popclip.app/dev/config.md, https://www.popclip.app/dev/actions.md, https://www.popclip.app/dev/options.md, https://www.popclip.app/dev/script-variables.md, https://www.popclip.app/dev/shell-script-actions.md
- Task ID: 65faddde-c639-45ec-8816-c5a69be9b8b0
- Tool call ID: call_871a6212b9bc980e7294c4fb
- Duration: 35ms

## Concepts
- web content extraction backend configuration
- Brave Search API limitations
- Popclip developer documentation

_Importance: 5 · Confidence: 1_
