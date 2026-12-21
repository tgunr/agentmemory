---
type: Error
title: Web extract failed for carltoncrafted.com due to Brave Search backend limitation
description: post_tool_call hook output
resource: agentmemory://observation/obs_mxubdmn1_e4478e0c9b30
tags: ["web extraction", "Brave Search", "backend configuration", "error"]
timestamp: 2026-12-19T11:08:44.125304+00:00
source: agentmemory
session_id: local-fb429fe609c3769e330da2bbe2286cf5654eb1619640298e64ffd42905e56eb8
importance: 3
confidence: 1
---
# Summary

A web_extract tool call attempted to extract content from https://carltoncrafted.com but returned an error because the configured backend (Brave Search Free) is search-only and cannot extract URL content. The error message advises setting web.extract_backend to firecrawl, tavily, keenable, exa, or parallel. The task and turn IDs are included for tracing the failed call.

## Facts
- Tool: web_extract
- URL: https://carltoncrafted.com
- Error: Brave Search (Free) is a search-only backend and cannot extract URL content
- Suggested backends: firecrawl, tavily, keenable, exa, or parallel
- Duration: 39 ms
- Task ID: local-fb429fe609c3769e330da2bbe2286cf5654eb1619640298e64ffd42905e56eb8

## Concepts
- web extraction
- Brave Search
- backend configuration

_Importance: 3 · Confidence: 1_
