---
type: Error
title: web_extract failed: Brave Search backend cannot extract URL content
description: Attempted to extract content from macmyths.com iCloud music download article
resource: agentmemory://observation/obs_my44tkdb_84cf23bf1ec1
tags: ["web extraction backend configuration", "Brave Search limitations", "error"]
timestamp: 2026-12-26T08:02:52.127977+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 3
confidence: 1
---
# Summary

The web_extract call failed because the configured Brave Search (Free) backend only supports search, not content extraction. The requested article about downloading music from iCloud Music Library to a Mac could not be retrieved. Switching the extract backend to firecrawl, tavily, keenable, exa, or parallel is required before retrying.

## Facts
- Tool web_extract failed with status error after 34ms
- Backend "Brave Search (Free)" is search-only and cannot extract URL content
- Target URL was https://macmyths.com/how-to-download-all-your-music-from-icloud-music-library-to-your-mac/
- Resolution: set web.extract_backend to one of firecrawl, tavily, keenable, exa, or parallel

## Concepts
- web extraction backend configuration
- Brave Search limitations

_Importance: 3 · Confidence: 1_
