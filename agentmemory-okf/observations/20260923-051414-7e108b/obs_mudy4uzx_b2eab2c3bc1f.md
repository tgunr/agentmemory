---
type: Error
title: web_extract failed: Brave Search backend is search-only
description: Attempted to extract content from OpenRouter and KiloCode documentation URLs
resource: agentmemory://observation/obs_mudy4uzx_b2eab2c3bc1f
tags: ["web extraction backend configuration", "Brave Search", "web.extract_backend", "error"]
timestamp: 2026-09-23T10:14:34.217547+00:00
source: agentmemory
session_id: 20260923_051414_7e108b
importance: 3
confidence: 1
---
# Summary

A web_extract call targeting two documentation URLs failed because the configured backend (Brave Search Free) only supports search, not content extraction. The error instructs to switch web.extract_backend to firecrawl, tavily, keenable, exa, or parallel to enable URL content extraction.

## Facts
- Tool: web_extract
- URLs attempted: https://openrouter.ai/docs/guides/routing/routers/auto-router and https://kilocode.ai/docs/advanced-usage/available-models
- Error: Brave Search (Free) is a search-only backend and cannot extract URL content
- Suggested backends: firecrawl, tavily, keenable, exa, or parallel
- Configuration required: Set web.extract_backend to one of the suggested backends

## Concepts
- web extraction backend configuration
- Brave Search
- web.extract_backend

_Importance: 3 · Confidence: 1_
