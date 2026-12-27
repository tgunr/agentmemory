---
type: CommandRun
title: Queried BTT trigger definition via local MCP server
description: curl POST to 127.0.0.1:64832/mcp calling run_javascript with ai.lookup_btt_trigger_definition
resource: agentmemory://observation/obs_mtmyj7xe_90d4fd176aa4
tags: ["BetterTouchTool trigger definition", "BTTTriggerConfig", "MCP server protocol", "run_javascript tool", "commandrun"]
timestamp: 2026-09-04T12:55:57.406570+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

A curl command posted a JSON-RPC request to a local MCP server, executing JavaScript that looked up BetterTouchTool trigger definition for triggerType 681. The response returned detailed documentation of BTT trigger types, configuration properties, and example JSON configurations for menu bar icons and other triggers. This matters because it reveals the schema and available properties for configuring BetterTouchTool triggers programmatically.

## Facts
- MCP server endpoint: http://127.0.0.1:64832/mcp
- Session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Method: tools/call, tool: run_javascript, id: 209
- JavaScript called ai.lookup_btt_trigger_definition({triggerType: 681, line_number: 571})
- Trigger type 681 = Menu Bar Icon (Shell Script content)
- Documented BTT trigger types: 674, 680, 681, 803, 789, 850
- Config properties include BTTTouchBarShellScriptString, BTTTouchBarScriptUpdateInterval, BTTTouchBarItemSFSymbolDefaultIcon
- Example JSON shows BTTTriggerType, BTTTriggerClass, BTTTriggerConfig, BTTActionsToExecute structure

## Concepts
- BetterTouchTool trigger definition
- BTTTriggerConfig
- MCP server protocol
- run_javascript tool

## Files
- `http://127.0.0.1:64832/mcp`

_Importance: 5 · Confidence: 1_
