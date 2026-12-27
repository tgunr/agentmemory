---
type: CommandRun
title: MCP BetterTouchTool search failed due to missing parameter
description: Terminal curl call to local MCP server on port 64832
resource: agentmemory://observation/obs_mtmz9rwg_2fc592e533af
tags: ["MCP server", "BetterTouchTool", "API error handling", "commandrun"]
timestamp: 2026-09-04T13:16:36.349178+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

A terminal curl command was executed to query the local BetterTouchTool MCP server for trigger and action definitions matching "BTTScriptType shell script". The HTTP request succeeded, but the underlying tool returned an error because the required parameter search_input was missing from the ai.search_bettertouchtool_trigger_and_action_definitions call.

## Facts
- Session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- MCP endpoint: http://127.0.0.1:64832/mcp
- Called method: tools/call with tool name run_javascript
- JavaScript query searched for "BTTScriptType shell script" via ai.search_bettertouchtool_trigger_and_action_definitions
- Error returned: Missing required parameter: search_input
- HTTP exit code: 0 (request succeeded, application logic failed)

## Concepts
- MCP server
- BetterTouchTool
- API error handling

_Importance: 4 · Confidence: 1_
