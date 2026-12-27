---
type: CommandRun
title: MCP tool call to btt_documentation failed: tool not found
description: curl POST to local MCP server at 127.0.0.1:64832/mcp
resource: agentmemory://observation/obs_mtmztiv1_5486b486e556
tags: ["MCP server", "tool not found", "BetterTouchTool", "BTT", "commandrun"]
timestamp: 2026-09-04T13:31:57.753621+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

The agent attempted to query BetterTouchTool documentation through a local MCP server by running JavaScript via the run_javascript tool. The btt_documentation tool was not available on the server, so the call returned an application error despite successful HTTP delivery.

## Facts
- Session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Endpoint: http://127.0.0.1:64832/mcp, method tools/call, id 282
- Called run_javascript with function invoking ai.btt_documentation({query: "menu bar shell script show result text"})
- Error returned: Tool not found: btt_documentation
- HTTP exit code 0 (application-level error, not transport error)

## Concepts
- MCP server
- tool not found
- BetterTouchTool
- BTT

## Files
- `none`

_Importance: 4 · Confidence: 1_
