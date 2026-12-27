---
type: CommandRun
title: Update BTT trigger script type to null via MCP
description: Clears BTTScriptType on trigger 8D84F1AD-D8A5-4EF8-88B6-6A5F968245E5
resource: agentmemory://observation/obs_mtmzw2lw_64ab74cdfdba
tags: ["BetterTouchTool", "BTT trigger", "MCP", "JSON-RPC", "commandrun"]
timestamp: 2026-09-04T13:33:56.656620+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

A JSON-RPC request to the local MCP server invoked run_javascript, which cleared the BTTScriptType field on a BetterTouchTool trigger. The operation completed successfully with the trigger UUID returned as updatedTrigger.

## Facts
- MCP endpoint http://127.0.0.1:64832/mcp called with session 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- run_javascript tool executed ai.update_btt_trigger with UUID 8D84F1AD-D8A5-4EF8-88B6-6A5F968245E5
- Config set BTTTriggerConfig.BTTScriptType to null
- Result: trigger updated successfully, no error

## Concepts
- BetterTouchTool
- BTT trigger
- MCP
- JSON-RPC

_Importance: 5 · Confidence: 1_
