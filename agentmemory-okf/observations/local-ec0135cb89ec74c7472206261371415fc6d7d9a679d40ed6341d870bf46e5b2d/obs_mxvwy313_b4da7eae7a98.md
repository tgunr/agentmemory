---
type: CommandRun
title: manage_connections returned status for 5 connected MCP servers
description: Tool called with state "connected"; all MCP servers report connected state
resource: agentmemory://observation/obs_mxvwy313_b4da7eae7a98
tags: ["MCP servers", "manage_connections", "stdio/http transport", "CONNECTION_REQUIRED", "commandrun"]
timestamp: 2026-12-20T14:00:16.595833+00:00
source: agentmemory
session_id: local-ec0135cb89ec74c7472206261371415fc6d7d9a679d40ed6341d870bf46e5b2d
importance: 4
confidence: 1
---
# Summary

The manage_connections tool was invoked to check connection state. It returned no active connectors but five MCP servers all in connected state, four via stdio and one (BTT) via HTTP, with tool counts ranging from 8 to 100.

## Facts
- Tool: manage_connections with input {"state": "connected"}
- connectors list is empty
- apple-mcp: stdio transport, 8 tools, connected
- comfyui: stdio transport, 100 tools, connected
- iMCP: stdio transport, 21 tools, connected
- redmine: stdio transport, 90 tools, connected
- BTT: http transport, 18 tools, connected
- Hint: connected=false returns CONNECTION_REQUIRED; use action 'connect' to start authorization; retired accounts kept for record

## Concepts
- MCP servers
- manage_connections
- stdio/http transport
- CONNECTION_REQUIRED

## Files
- `manage_connections`

_Importance: 4 · Confidence: 1_
