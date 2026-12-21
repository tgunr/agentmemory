---
type: Error
title: Web extraction failed: Brave Search backend cannot extract URL content
description: Attempting to fetch https://opencode.ai/docs/mcp-servers/
resource: agentmemory://observation/obs_mrtm3py0_d01e3767a3bd
tags: ["web_extract", "Brave Search backend", "MCP servers", "extraction backend configuration", "error"]
timestamp: 2026-07-20T19:22:57.425459+00:00
source: agentmemory
session_id: 20260720_141942_a3ced1
importance: 2
confidence: 1
---
# Summary

The agent tried to extract documentation about MCP servers from opencode.ai, but the configured Brave Search free backend only supports search and cannot extract page content. The call failed and no documentation content was retrieved; a different extraction backend must be configured.

## Facts
- web_extract on https://opencode.ai/docs/mcp-servers/ returned success: false
- Error: "Brave Search (Free) is a search-only backend and cannot extract URL content."
- Suggested fix: set web.extract_backend to firecrawl, tavily, exa, or parallel.

## Concepts
- web_extract
- Brave Search backend
- MCP servers
- extraction backend configuration

## Files
- `https://opencode.ai/docs/mcp-servers/`

_Importance: 2 · Confidence: 1_
