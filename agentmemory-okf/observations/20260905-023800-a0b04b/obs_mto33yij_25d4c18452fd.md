---
type: WebFetch
title: Web extract failed: Brave Search backend cannot extract URL
description: Attempted to fetch a models endpoint; URL extraction was unavailable
resource: agentmemory://observation/obs_mto33yij_25d4c18452fd
tags: ["web_extract", "web.extract_backend", "Brave Search free backend", "URL extraction backend configuration", "Firecrawl", "Tavily", "Keenable", "Exa", "webfetch"]
timestamp: 2026-09-05T07:51:49.624597+00:00
source: agentmemory
session_id: 20260905_023800_a0b04b
importance: 2
confidence: 1
---
# Summary

A web_extract call attempted to retrieve content from inference-api.nousresearch.com/v1/models with a 5000-character limit. It failed because the configured Brave Search free backend is search-only and cannot extract URL content; the response recommends changing web.extract_backend to a supported extraction service.

## Facts
- web_extract was called on https://inference-api.nousresearch.com/v1/models with char_limit 5000.
- The request failed and returned no model data.
- Error states Brave Search (Free) is a search-only backend and cannot extract URL content.
- The error advises setting web.extract_backend to firecrawl, tavily, keenable, exa, or parallel.

## Concepts
- web_extract
- web.extract_backend
- Brave Search free backend
- URL extraction backend configuration
- Firecrawl
- Tavily
- Keenable
- Exa
- Parallel

_Importance: 2 · Confidence: 1_
