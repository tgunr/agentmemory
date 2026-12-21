---
type: Error
title: web_extract failed: Brave Search backend cannot extract URLs
description: Attempted to fetch Hermes Agent configuration and provider docs
resource: agentmemory://observation/obs_mufm5xfn_372ed8e07833
tags: ["web_extract", "search backend", "URL extraction", "Brave Search", "web.extract_backend configuration", "error"]
timestamp: 2026-09-24T14:15:00.990268+00:00
source: agentmemory
session_id: 20260924_091419_9cba88
importance: 2
confidence: 1
---
# Summary

The agent tried to extract documentation from two Hermes Agent pages, but the configured Brave Search free backend does not support URL content extraction. The call failed and no documentation content was retrieved.

## Facts
- web_extract was called on https://hermes-agent.nousresearch.com/docs/user-guide/configuration and https://hermes-agent.nousresearch.com/docs/user-guide/providers with char_limit 20000.
- Extraction failed because Brave Search (Free) is search-only and cannot extract URL content.
- The fix requires setting web.extract_backend to firecrawl, tavily, keenable, exa, or parallel.

## Concepts
- web_extract
- search backend
- URL extraction
- Brave Search
- web.extract_backend configuration

## Files
- `https://hermes-agent.nousresearch.com/docs/user-guide/configuration`
- `https://hermes-agent.nousresearch.com/docs/user-guide/providers`

_Importance: 2 · Confidence: 1_
