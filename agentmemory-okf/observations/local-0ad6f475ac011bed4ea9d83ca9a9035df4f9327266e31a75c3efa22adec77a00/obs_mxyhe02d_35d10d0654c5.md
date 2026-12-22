---
type: CommandRun
title: web_extract failed: Brave Search Free cannot extract URL content
description: Attempted to extract https://hermes-agent.nousresearch.com/docs/user-guide/desktop
resource: agentmemory://observation/obs_mxyhe02d_35d10d0654c5
tags: ["web extraction", "Brave Search API", "URL content extraction", "search backend configuration", "commandrun"]
timestamp: 2026-12-22T09:08:03.925917+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 4
confidence: 1
---
# Summary

The web_extract tool failed to retrieve content from the Hermes Agent desktop documentation because the configured backend (Brave Search Free) only supports search, not URL content extraction. The error instructs to set web.extract_backend to firecrawl, tavily, keenable, exa, or parallel. This is a backend configuration limitation, not a target-site or network issue.

## Facts
- Tool: web_extract, duration 14ms, status: error, is_error: true
- Target URL: https://hermes-agent.nousresearch.com/docs/user-guide/desktop
- Error: Brave Search (Free) is a search-only backend and cannot extract URL content
- Suggested backends: firecrawl, tavily, keenable, exa, parallel
- Task ID: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00

## Concepts
- web extraction
- Brave Search API
- URL content extraction
- search backend configuration

_Importance: 4 · Confidence: 1_
