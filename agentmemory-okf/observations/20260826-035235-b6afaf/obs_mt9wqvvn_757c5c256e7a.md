---
type: Error
title: web_extract failed: Brave Search Free is search-only
description: Attempted to extract https://hermes-agent.nousresearch.com/docs/user-guide/configuring-models
resource: agentmemory://observation/obs_mt9wqvvn_757c5c256e7a
tags: ["web content extraction", "web.extract_backend configuration", "Brave Search API limitations", "error"]
timestamp: 2026-08-26T09:44:55.521440+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

A web_extract call to fetch the Hermes agent model configuration docs failed because the active backend (Brave Search Free) only supports search, not URL content extraction. The user must switch web.extract_backend to firecrawl, tavily, exa, or parallel to retrieve page content.

## Facts
- Tool web_extract was called with URL https://hermes-agent.nousresearch.com/docs/user-guide/configuring-models
- Error: Brave Search (Free) is a search-only backend and cannot extract URL content
- Suggested backends: firecrawl, tavily, exa, or parallel
- Configuration key to change: web.extract_backend

## Concepts
- web content extraction
- web.extract_backend configuration
- Brave Search API limitations

_Importance: 5 · Confidence: 1_
