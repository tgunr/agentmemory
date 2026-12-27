---
type: CommandRun
title: MCP tool call to search BTT action definitions
description: queried local MCP server for BetterTouchTool script action definitions
resource: agentmemory://observation/obs_mtmz9yh6_f6747b08c83b
tags: ["BetterTouchTool", "MCP protocol", "BTT action definitions", "BTTPredefinedActionType", "shell script task", "Swift script execution", "commandrun"]
timestamp: 2026-09-04T13:16:44.872226+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

A curl POST was sent to a local MCP server to execute JavaScript that searched BetterTouchTool trigger and action definitions for "BTTScriptType shell script value". The search returned 5 results, including details on the Shell Script Task action (BTTPredefinedActionType 206) and the Run Swift Script action (BTTPredefinedActionType 691, BTTScriptType 5), covering parameters, execution modes, and the btt object API for Swift scripts.

## Facts
- MCP server endpoint: http://127.0.0.1:64832/mcp
- Session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Method: tools/call with run_javascript, id 230
- Search query: "BTTScriptType shell script value"
- Found 5 results for the search query
- Shell Script Task: BTTPredefinedActionType 206, requires BTTShellTaskActionConfig in format launchPath:::parameters:::-:::environmentVars
- Run Swift Script: BTTPredefinedActionType 691, BTTScriptType 5, supports inline (0), preset folder file (1), external file (2/3)
- Swift execution modes: 0 separate process (default), 1 inside BetterTouchTool
- BTT variable placeholders are NOT substituted into Swift source; use btt object methods instead
- Documentation URL: https://docs.folivora.ai/docs/actions/action-definitions/
- Exit code: 0, no error

## Concepts
- BetterTouchTool
- MCP protocol
- BTT action definitions
- BTTPredefinedActionType
- shell script task
- Swift script execution

## Files
- `http://127.0.0.1:64832/mcp`

_Importance: 5 · Confidence: 1_
