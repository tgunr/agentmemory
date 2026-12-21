---
type: Error
title: web_extract failed: Brave Search free backend cannot extract URL content
description: Attempted extraction of Hermes Agent docs pages (mixture-of-agents, CLI commands) via web_extract
resource: agentmemory://observation/obs_mtk40cws_6ff369c7099f
tags: ["web_extract backend configuration", "Brave Search free backend limitation", "URL content extraction", "Hermes Agent documentation", "error"]
timestamp: 2026-09-02T13:05:56.568883+00:00
source: agentmemory
session_id: 20260902_080338_bb0260
importance: 4
confidence: 1
---
# Summary

A web_extract call to fetch two Hermes Agent documentation pages failed because the configured Brave Search free backend is search-only and does not support content extraction. No content was retrieved; the environment needs a proper extraction backend configured before documentation fetching will work.

## Facts
- Tool web_extract returned success: false with error "Brave Search (Free) is a search-only backend and cannot extract URL content."
- Requested URLs were https://hermes-agent.nousresearch.com/docs/user-guide/features/mixture-of-agents and https://hermes-agent.nousresearch.com/docs/reference/cli-commands with char_limit 8000.
- Fix: configure web.extract_backend to firecrawl, tavily, keenable, exa, or parallel.

## Concepts
- web_extract backend configuration
- Brave Search free backend limitation
- URL content extraction
- Hermes Agent documentation

## Files
- `https://hermes-agent.nousresearch.com/docs/user-guide/features/mixture-of-agents`
- `https://hermes-agent.nousresearch.com/docs/reference/cli-commands`

_Importance: 4 · Confidence: 1_
