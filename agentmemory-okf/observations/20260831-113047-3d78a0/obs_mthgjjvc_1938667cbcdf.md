---
type: Error
title: web_extract failed: Brave Search cannot extract URL content
description: Attempt to fetch Abacus AI API docs for listChatSessions
resource: agentmemory://observation/obs_mthgjjvc_1938667cbcdf
tags: ["web extraction backend configuration", "Brave Search limitation", "error"]
timestamp: 2026-08-31T16:33:28.918018+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 3
confidence: 1
---
# Summary

The attempted extraction of the Abacus AI API reference page for listChatSessions failed because the configured backend (Brave Search) does not support content extraction. To retrieve page content, the extract backend must be switched to firecrawl, tavily, exa, or parallel.

## Facts
- Tool web_extract was called on URL https://abacus.ai/help/api/ref/ai_chat/listChatSessions with char_limit 12000
- Backend in use was Brave Search (Free), which is search-only and cannot extract URL content
- Error instructs setting web.extract_backend to firecrawl, tavily, exa, or parallel

## Concepts
- web extraction backend configuration
- Brave Search limitation

_Importance: 3 · Confidence: 1_
