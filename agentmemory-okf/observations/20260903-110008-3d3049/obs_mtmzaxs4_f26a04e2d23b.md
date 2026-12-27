---
type: CommandRun
title: MCP tools/call failed: btt_documentation tool not found
description: curl POST to local MCP server on port 64832 with session 8372295C-0BBD-4C82-8381-A49E9DACC0BA
resource: agentmemory://observation/obs_mtmzaxs4_f26a04e2d23b
tags: ["MCP (Model Context Protocol)", "JSON-RPC 2.0", "run_javascript tool", "btt_documentation", "BetterTouchTool documentation", "commandrun"]
timestamp: 2026-09-04T13:17:30.624179+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

A terminal curl command was executed to invoke the run_javascript tool via a local MCP server. The JavaScript payload tried to use ai.btt_documentation to fetch documentation from folivora.ai, but the MCP server responded that the btt_documentation tool does not exist. This indicates the target tool is unavailable or misnamed in the MCP server registry.

## Facts
- Command used curl to POST JSON-RPC 2.0 to http://127.0.0.1:64832/mcp with Mcp-Session-Id header
- Method was tools/call, tool name run_javascript, id 233
- The JavaScript function attempted to call ai.btt_documentation with URL https://docs.folivora.ai/docs/other-triggers/statusbar-items
- Result error: "Tool not found: btt_documentation"
- Shell exit code was 0; the error originated from the MCP server, not curl

## Concepts
- MCP (Model Context Protocol)
- JSON-RPC 2.0
- run_javascript tool
- btt_documentation
- BetterTouchTool documentation

## Files
- `http://127.0.0.1:64832/mcp`

_Importance: 4 · Confidence: 1_
