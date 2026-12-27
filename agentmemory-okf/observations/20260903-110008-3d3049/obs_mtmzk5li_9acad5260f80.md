---
type: CommandRun
title: MCP update_trigger tool unavailable error
description: cURL POST to local MCP server at 127.0.0.1:64832/mcp
resource: agentmemory://observation/obs_mtmzk5li_9acad5260f80
tags: ["MCP protocol", "BetterTouchTool trigger management", "API tool name mismatch", "commandrun"]
timestamp: 2026-09-04T13:24:40.657684+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

A cURL request to the local MCP server attempted to update a BetterTouchTool trigger through run_javascript calling ai.update_trigger, but the tool name is not available in this chat configuration. The error response lists update_btt_trigger as the correct available tool, indicating a naming mismatch. The request succeeded at HTTP level but returned the error embedded in the JSON-RPC result content.

## Facts
- Session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Called run_javascript via ai.update_trigger for trigger UUID 8D84F1AD-D8A5-4EF8-88B6-6A5F968245E5
- Error returned: Tool 'update_trigger' is not available in this chat configuration
- Available alternative tool listed: update_btt_trigger
- HTTP exit code 0; JSON-RPC isError false but result text contains the tool error

## Concepts
- MCP protocol
- BetterTouchTool trigger management
- API tool name mismatch

_Importance: 4 · Confidence: 1_
