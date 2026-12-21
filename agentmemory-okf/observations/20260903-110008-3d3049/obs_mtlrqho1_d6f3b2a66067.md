---
type: CommandRun
title: MCP run_javascript call returned missing parameter error
description: curl POST to local MCP server on port 64832 with session 8372295C-0BBD-4C82-8381-A49E9DACC0BA
resource: agentmemory://observation/obs_mtlrqho1_d6f3b2a66067
tags: ["MCP protocol", "BetterTouchTool API", "parameter validation error", "commandrun"]
timestamp: 2026-09-03T16:57:53.134198+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

A curl request to the local MCP server executed a JavaScript function via the run_javascript tool to search BetterTouchTool trigger/action definitions. The underlying API call failed because the required parameter name is search_input, not query, revealing a parameter mismatch in the BTT MCP integration.

## Facts
- Target endpoint: http://127.0.0.1:64832/mcp using Mcp-Session-Id header
- Invoked tool: run_javascript with id 13, calling ai.search_bettertouchtool_trigger_and_action_definitions
- Query passed: "open URL in default browser action"
- Returned error: Missing required parameter: search_input
- Shell exit code: 0, no transport-level error

## Concepts
- MCP protocol
- BetterTouchTool API
- parameter validation error

_Importance: 5 · Confidence: 1_
