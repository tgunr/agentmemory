---
type: CommandRun
title: MCP tool call get_selected_btt_trigger returned unknown tool error
description: curl POST to local MCP server at 127.0.0.1:64832/mcp
resource: agentmemory://observation/obs_mtm2ar11_0f32fc1cc145
tags: ["MCP (Model Context Protocol)", "JSON-RPC tool call", "BTT (BetterTouchTool) trigger", "commandrun"]
timestamp: 2026-09-03T21:53:34.539186+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 3
confidence: 1
---
# Summary

A terminal curl command was executed to invoke the MCP tool get_selected_btt_trigger against a local server. The server responded with a JSON-RPC error indicating the tool is unknown or unavailable, meaning the requested BTT trigger lookup is not supported by the connected server.

## Facts
- Session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Called method: tools/call with tool name get_selected_btt_trigger and empty arguments
- Endpoint: http://127.0.0.1:64832/mcp with header Mcp-Session-Id
- Server error: Unknown or unavailable tool: get_selected_btt_trigger, code -32602
- JSON-RPC version 2.0, request id 108, exit code 0

## Concepts
- MCP (Model Context Protocol)
- JSON-RPC tool call
- BTT (BetterTouchTool) trigger

## Files
- `terminal`

_Importance: 3 · Confidence: 1_
