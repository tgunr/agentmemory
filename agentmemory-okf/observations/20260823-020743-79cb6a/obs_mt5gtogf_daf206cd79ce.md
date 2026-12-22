---
type: WebFetch
title: Web URL extraction blocked by search-only backend
description: Attempted to extract Hermes AI changelog and GitHub releases
resource: agentmemory://observation/obs_mt5gtogf_daf206cd79ce
tags: ["web extraction", "backend configuration", "webfetch"]
timestamp: 2026-08-23T07:08:07.308012+00:00
source: agentmemory
session_id: 20260823_020743_79cb6a
importance: 3
confidence: 1
---
# Summary

An attempt to extract content from the Hermes AI changelog and GitHub releases page failed because the configured web extraction backend (Brave Search Free) only supports search, not URL content extraction. The operation requires switching to firecrawl, tavily, exa, or parallel to retrieve page content.

## Facts
- Tool web_extract was called with URLs: https://hermes-ai.net/changelog/ and https://github.com/NousResearch/hermes-agent/releases
- Extraction failed: Brave Search (Free) is a search-only backend and cannot extract URL content
- Required backend must be set to firecrawl, tavily, exa, or parallel for URL extraction

## Concepts
- web extraction
- backend configuration

_Importance: 3 · Confidence: 1_
