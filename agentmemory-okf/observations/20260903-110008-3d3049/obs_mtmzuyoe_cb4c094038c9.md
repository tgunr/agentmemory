---
type: CommandRun
title: Updated BetterTouchTool trigger via MCP JavaScript execution
description: POST to local MCP server at 127.0.0.1:64832/mcp
resource: agentmemory://observation/obs_mtmzuyoe_cb4c094038c9
tags: ["MCP protocol", "BetterTouchTool trigger configuration", "run_javascript tool", "commandrun"]
timestamp: 2026-09-04T13:33:04.907596+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

A curl POST was sent to the local MCP server running ai.update_btt_trigger through a run_javascript tool call. The trigger configuration was modified to execute "echo HELLO123" with a 5-second update interval. The operation succeeded, confirming the trigger was updated.

## Facts
- Session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Target trigger UUID: 8D84F1AD-D8A5-4EF8-88B6-6A5F968245E5
- Configured shell script string: echo HELLO123
- Update interval: 5 seconds, only show icon: disabled
- Execution result: updatedTrigger returned 8D84F1AD-D8A5-4EF8-88B6-6A5F968245E5, isError: false

## Concepts
- MCP protocol
- BetterTouchTool trigger configuration
- run_javascript tool

## Files
- `http://127.0.0.1:64832/mcp`

_Importance: 5 · Confidence: 1_
