---
type: WebFetch
title: URL extraction failed: Brave Search backend cannot extract content
description: Attempt to extract content from https://sapphire-quiet-vivid-giant.grok.me
resource: agentmemory://observation/obs_mtoacwe9_5f4caf57a434
tags: ["web extraction", "Brave Search backend", "Firecrawl", "Tavily", "Keenable", "Exa", "Parallel", "webfetch"]
timestamp: 2026-09-05T11:14:44.091384+00:00
source: agentmemory
session_id: 20260905_055705_12b948
importance: 1
confidence: 1
---
# Summary

A web extraction request was made for the specified URL, but the configured Brave Search free backend only supports search and returned an error. The operation did not retrieve page content and requires switching to a supported extraction backend.

## Facts
- The web_extract call targeted https://sapphire-quiet-vivid-giant.grok.me.
- The request failed because Brave Search (Free) is a search-only backend and cannot extract URL content.
- The error indicates web.extract_backend must be set to firecrawl, tavily, keenable, exa, or parallel.

## Concepts
- web extraction
- Brave Search backend
- Firecrawl
- Tavily
- Keenable
- Exa
- Parallel

_Importance: 1 · Confidence: 1_
