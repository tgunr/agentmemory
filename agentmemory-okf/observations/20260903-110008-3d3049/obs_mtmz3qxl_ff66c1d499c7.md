---
type: CommandRun
title: MCP tools/call executed JavaScript click automation
description: curl POST to localhost MCP server performed left click at (4515,15)
resource: agentmemory://observation/obs_mtmz3qxl_ff66c1d499c7
tags: ["Model Context Protocol", "MCP tools/call", "run_javascript", "ai.click browser automation", "commandrun"]
timestamp: 2026-09-04T13:11:55.157649+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

A terminal curl command sent a JSON-RPC 2.0 request to a local MCP server on port 64832, invoking the run_javascript tool to execute browser automation code. The JavaScript called ai.click at screen coordinates (4515, 15), successfully performing a left click as confirmed by the tool response. This demonstrates programmatic UI interaction through the Model Context Protocol.

## Facts
- Executed curl POST to http://127.0.0.1:64832/mcp with Mcp-Session-Id header
- Called MCP method tools/call with tool name run_javascript
- JavaScript function used ai.click({x:4515, y:15}) to perform left click
- Result confirmed: "Performed left click at (4515,15)" with isError:false

## Concepts
- Model Context Protocol
- MCP tools/call
- run_javascript
- ai.click browser automation

_Importance: 5 · Confidence: 1_
