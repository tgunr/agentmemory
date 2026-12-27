---
type: CommandRun
title: MCP tool call ocr_window returned unknown tool error
description: curl POST to local MCP server at 127.0.0.1:64832/mcp
resource: agentmemory://observation/obs_mtm2al47_eeda84ffb90a
tags: ["MCP protocol", "JSON-RPC tools/call", "tool registration", "commandrun"]
timestamp: 2026-09-03T21:53:26.880951+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

An MCP tools/call request was sent via curl to a locally running MCP server on port 64832, invoking a tool named ocr_window. The server responded with a JSON-RPC error indicating the tool is unknown or unavailable, suggesting the tool is not registered or the server does not expose it.

## Facts
- Session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Endpoint: http://127.0.0.1:64832/mcp
- JSON-RPC method: tools/call, tool name: ocr_window, id: 107
- Server response: error code -32602, message "Unknown or unavailable tool: ocr_window"
- Command exit code: 0, no shell error

## Concepts
- MCP protocol
- JSON-RPC tools/call
- tool registration

## Files
- `http://127.0.0.1:64832/mcp`

_Importance: 4 · Confidence: 1_
