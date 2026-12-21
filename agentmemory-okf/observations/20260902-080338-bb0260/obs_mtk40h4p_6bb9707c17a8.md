---
type: Error
title: web_extract failed: Brave Search backend cannot extract URL content
description: Attempt to fetch the Mixture of Agents documentation page from hermes-agent.nousresearch.com failed due to backend configuration
resource: agentmemory://observation/obs_mtk40h4p_6bb9707c17a8
tags: ["web extract backend configuration", "Brave Search Free limitations", "Mixture of Agents documentation", "URL content extraction", "error"]
timestamp: 2026-09-02T13:06:02.038815+00:00
source: agentmemory
session_id: 20260902_080338_bb0260
importance: 2
confidence: 1
---
# Summary

An attempt to extract the Mixture of Agents documentation page failed because the configured web extraction backend is Brave Search Free, which only supports search rather than page content extraction. The operation produced no usable content, so any information from that docs page is currently unavailable until a supported extraction backend is configured.

## Facts
- Tool used: web_extract with a single URL: https://hermes-agent.nousresearch.com/docs/user-guide/features/mixture-of-agents
- Request had char_limit set to 8000
- The call returned success: false with the error that Brave Search (Free) is a search-only backend and cannot extract URL content
- The error recommends setting web.extract_backend to firecrawl, tavily, keenable, exa, or parallel
- No document content was retrieved; the Mixture of Agents page remains unread

## Concepts
- web extract backend configuration
- Brave Search Free limitations
- Mixture of Agents documentation
- URL content extraction

## Files
- `https://hermes-agent.nousresearch.com/docs/user-guide/features/mixture-of-agents`

_Importance: 2 · Confidence: 1_
