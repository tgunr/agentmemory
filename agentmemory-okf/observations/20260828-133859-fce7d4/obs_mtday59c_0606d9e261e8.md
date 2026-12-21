---
type: Error
title: web_extract blocked by search-only Brave backend
description: Attempted to extract two epoxy product pages
resource: agentmemory://observation/obs_mtday59c_0606d9e261e8
tags: ["web content extraction", "backend configuration", "error"]
timestamp: 2026-08-28T18:45:47.422703+00:00
source: agentmemory
session_id: 20260828_133859_fce7d4
importance: 2
confidence: 1
---
# Summary

The web_extract tool failed to retrieve content from two epoxy product URLs because the active backend (Brave Search Free) supports search only, not page extraction. The error instructs to switch the extract backend to firecrawl, tavily, exa, or parallel to enable URL content fetching.

## Facts
- Tool web_extract called with URLs: https://iceepoxy.com/products/ice-thin-flood-coat-crystal-epoxy and https://www.epoxy.com/epoxy-tabletop-resin.aspx
- Error: Brave Search (Free) is search-only and cannot extract URL content
- Required backend change: set web.extract_backend to firecrawl, tavily, exa, or parallel

## Concepts
- web content extraction
- backend configuration

_Importance: 2 · Confidence: 1_
