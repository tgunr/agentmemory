---
type: Error
title: web_extract fails: Brave Search backend is search-only
description: Attempted to extract three PopClip developer documentation URLs
resource: agentmemory://observation/obs_mxucdv7w_ab792d501d0a
tags: ["web scraping", "URL content extraction", "search backend configuration", "Brave Search API", "PopClip JS actions documentation", "error"]
timestamp: 2026-12-19T11:36:54.860039+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 3
confidence: 1
---
# Summary

A web_extract call targeting three PopClip developer documentation URLs failed because the configured Brave Search (Free) backend is search-only and cannot extract page content. The error message suggests switching to firecrawl, tavily, keenable, exa, or parallel for URL extraction. No content was retrieved; the task must be retried with a supported extraction backend.

## Facts
- Tool: web_extract
- URLs: https://www.popclip.app/dev/js-actions, https://www.popclip.app/dev/popclip-js, https://www.popclip.app/dev/actions
- Error: Brave Search (Free) is a search-only backend and cannot extract URL content
- Suggested backends: firecrawl, tavily, keenable, exa, or parallel
- Duration: 81 ms
- Task ID: f52d0758-1a55-42b6-b0c8-c774d9f69415
- Tool call ID: call_0e756c7c3b0ebacd990ea8d3

## Concepts
- web scraping
- URL content extraction
- search backend configuration
- Brave Search API
- PopClip JS actions documentation

_Importance: 3 · Confidence: 1_
