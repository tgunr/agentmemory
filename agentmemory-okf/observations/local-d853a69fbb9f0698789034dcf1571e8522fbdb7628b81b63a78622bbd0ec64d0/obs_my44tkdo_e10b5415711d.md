---
type: Error
title: web_extract failed due to Brave Search backend limitation
description: Attempted to extract Reddit thread content
resource: agentmemory://observation/obs_my44tkdo_e10b5415711d
tags: ["web_extract backend configuration", "Brave Search limitation", "error"]
timestamp: 2026-12-26T08:02:52.140175+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 3
confidence: 1
---
# Summary

The web_extract call attempted to fetch content from a Reddit thread about Apple Music downloaded tracks showing incorrectly as not downloaded. It failed because the configured Brave Search (Free) backend is search-only and does not support URL content extraction. Switching the extract backend to firecrawl, tavily, keenable, exa, or parallel is required to retrieve the page content.

## Facts
- Tool web_extract failed with status error after 45ms
- Target URL: https://www.reddit.com/r/AppleMusic/comments/1mr5m8h/downloaded_tracks_incorrectly_show_as_not/
- Brave Search (Free) is a search-only backend and cannot extract URL content
- Suggested fix: set web.extract_backend to firecrawl, tavily, keenable, exa, or parallel

## Concepts
- web_extract backend configuration
- Brave Search limitation

_Importance: 3 · Confidence: 1_
