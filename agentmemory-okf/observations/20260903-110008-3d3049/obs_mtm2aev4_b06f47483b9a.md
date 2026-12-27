---
type: CommandRun
title: MCP tool call find_ui_elements returned unknown tool error
description: POST to local MCP server at 127.0.0.1:64832/mcp
resource: agentmemory://observation/obs_mtm2aev4_b06f47483b9a
tags: ["MCP protocol", "Model Context Protocol", "JSON-RPC error handling", "tool discovery", "commandrun"]
timestamp: 2026-09-03T21:53:18.773912+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

A curl command invoked the local MCP server's tools/call method requesting find_ui_elements with query "Kilo". The server responded with a JSON-RPC error indicating the tool is unknown or unavailable. The command itself exited successfully (code 0), so the failure is at the protocol level, not the transport level.

## Facts
- Tool name find_ui_elements is unknown or unavailable on the MCP server (JSON-RPC code -32602)
- Request used session ID 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- MCP endpoint is http://127.0.0.1:64832/mcp, method tools/call, query "Kilo"
- Exit code was 0 despite the JSON-RPC error response

## Concepts
- MCP protocol
- Model Context Protocol
- JSON-RPC error handling
- tool discovery

## Files
- `http://127.0.0.1:64832/mcp`

_Importance: 5 · Confidence: 1_
