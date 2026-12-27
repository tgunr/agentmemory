---
type: Error
title: web_extract failed: Brave Search Free cannot extract URL content
description: Attempted to extract https://support.plex.tv/articles/205568377-adding-local-artist-and-music-videos/
resource: agentmemory://observation/obs_mxz1mbar_e2139c2942c1
tags: ["web content extraction", "web.extract_backend configuration", "Brave Search API limitations", "error"]
timestamp: 2026-12-22T18:34:24.051042+00:00
source: agentmemory
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
importance: 3
confidence: 1
---
# Summary

The web_extract tool returned an error when trying to extract content from a Plex support article about adding local artist and music videos. The configured web.extract_backend (Brave Search Free) only supports search, not URL content extraction, so the operation failed. The error message recommends switching to firecrawl, tavily, keenable, exa, or parallel for content extraction.

## Facts
- Tool: web_extract
- URL: https://support.plex.tv/articles/205568377-adding-local-artist-and-music-videos/
- Error: Brave Search (Free) is a search-only backend and cannot extract URL content
- Suggested backends: firecrawl, tavily, keenable, exa, parallel
- Status: error, is_error: true, duration_ms: 1340

## Concepts
- web content extraction
- web.extract_backend configuration
- Brave Search API limitations

_Importance: 3 · Confidence: 1_
