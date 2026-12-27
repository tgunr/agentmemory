---
type: CommandRun
title: MCP web_fetch request returns 404 for folivora docs
description: Terminal curl to local MCP server on port 64832
resource: agentmemory://observation/obs_mtmzbxi4_3e3e6c70044d
tags: ["MCP server", "JSON-RPC 2.0", "ai.web_fetch", "HTTP 404", "docs.folivora.ai", "commandrun"]
timestamp: 2026-09-04T13:18:16.921634+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 3
confidence: 1
---
# Summary

A terminal command sent a curl POST to a local MCP server, calling run_javascript which attempted to retrieve JSON documentation from docs.folivora.ai. The MCP server processed the JSON-RPC request successfully, but the underlying ai.web_fetch call received an HTTP 404, meaning the target documentation endpoint was not found.

## Facts
- MCP server endpoint: http://127.0.0.1:64832/mcp
- Session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Invoked run_javascript tool using ai.web_fetch to fetch https://docs.folivora.ai/docs/json/menubar
- Web fetch failed with HTTP error: 404
- JSON-RPC 2.0 response id 238 returned isError:false but content text contained the 404 error

## Concepts
- MCP server
- JSON-RPC 2.0
- ai.web_fetch
- HTTP 404
- docs.folivora.ai

_Importance: 3 · Confidence: 1_
