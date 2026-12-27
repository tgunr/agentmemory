---
type: discovery
title: Connection status shows six connected MCP servers
description: manage_connections action=status returned connector and MCP server inventory
resource: agentmemory://observation/obs_my1mpgm0_95bdd6877d2a
tags: ["manage_connections", "MCP server inventory", "connection status", "stdio transport", "HTTP transport", "CONNECTION_REQUIRED", "discovery"]
timestamp: 2026-12-24T14:00:15.192610+00:00
source: agentmemory
session_id: local-65e33402b547ed4e890825c4a6e322a2e0b5bfddc466719a83f65bc3cff3d957
importance: 3
confidence: 1
---
# Summary

A manage_connections status check reported no connector accounts but six connected MCP servers with listed tool counts. This inventory establishes available integrations and indicates that connectors still need individual authorization before use.

## Facts
- manage_connections status call succeeded with is_error=false and duration_ms=3222 for cron task a9b330e497a5:01d4636e30f749d3ac11239ead670255.
- connectors array is empty, so no named connector accounts are currently listed.
- agentmemory is a connected stdio MCP server with 54 tools.
- apple-mcp is a connected stdio MCP server with 8 tools.
- comfyui is a connected stdio MCP server with 100 tools.
- iMCP is a connected stdio MCP server with 21 tools.
- redmine is a connected stdio MCP server with 90 tools.
- BTT is a connected HTTP MCP server with 18 tools.
- Hint states connected=false means connector calls return CONNECTION_REQUIRED; use action connect to start authorization; accounts lists each account by alias and vendor label; address unnamed accounts by label; a retired account replaced by reconnect is kept only for the record.

## Concepts
- manage_connections
- MCP server inventory
- connection status
- stdio transport
- HTTP transport
- CONNECTION_REQUIRED

_Importance: 3 · Confidence: 1_
