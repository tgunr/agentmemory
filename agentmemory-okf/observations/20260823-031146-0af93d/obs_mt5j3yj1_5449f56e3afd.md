---
type: WebFetch
title: Failed to extract Hermes Agent documentation pages
description: URL extraction attempted for desktop and sessions docs using web_extract
resource: agentmemory://observation/obs_mt5j3yj1_5449f56e3afd
tags: ["web extraction", "Brave Search backend limitation", "URL content retrieval", "fetch backend configuration", "webfetch"]
timestamp: 2026-08-23T08:12:06.150801+00:00
source: agentmemory
session_id: 20260823_031146_0af93d
importance: 2
confidence: 1
---
# Summary

An attempt was made to extract content from two Hermes Agent documentation pages. The extraction failed because the configured Brave Search backend only supports search, not URL content extraction. No documentation content was retrieved, so configuration would need to change before retrying.

## Facts
- The web_extract request targeted https://hermes-agent.nousresearch.com/docs/user-guide/desktop and https://hermes-agent.nousresearch.com/docs/user-guide/sessions.
- The request returned success false.
- The error states Brave Search (Free) is a search-only backend and cannot extract URL content.
- The error recommends setting web.extract_backend to firecrawl, tavily, exa, or parallel.

## Concepts
- web extraction
- Brave Search backend limitation
- URL content retrieval
- fetch backend configuration

_Importance: 2 · Confidence: 1_
