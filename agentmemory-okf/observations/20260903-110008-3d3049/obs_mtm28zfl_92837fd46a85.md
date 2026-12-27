---
type: CommandRun
title: Queried BTT documentation via MCP for Run Shell Script action types
description: POST to local MCP server at 127.0.0.1:64832 using session 8372295C-0BBD-4C82-8381-A49E9DACC0BA
resource: agentmemory://observation/obs_mtm28zfl_92837fd46a85
tags: ["BetterTouchTool BTTPredefinedActionType", "BTTShellTaskActionConfig", "MCP tools/call run_javascript", "btt object scripting API", "commandrun"]
timestamp: 2026-09-03T21:52:12.110566+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

An MCP tool call searched BetterTouchTool documentation for shell script action configuration. The results enumerate BTTPredefinedActionType constants and their parameters, document the BTTShellTaskActionConfig launchPath format, and describe the btt scripting API with two execution modes. This information is relevant for implementing or integrating BetterTouchTool shell script automation.

## Facts
- MCP server is running locally on port 64832 at endpoint /mcp
- Used tools/call with run_javascript to invoke ai.search_bettertouchtool_documentation
- Search query was "Run Shell Script action BTTPredefinedActionType BTTShellScriptString"
- Found 5 documentation results covering BTTPredefinedActionType values: 138 (Automator), 295 (Apple Shortcut), 519 (Trigger Shortcut from System Settings), 105 (Open BTT Preferences), 374 (Open Specific BTT Settings), 55 (Restart BTT), 691 (Swift script execution)
- BTTShellTaskActionConfig uses launchPath parameter format e.g. "/bin/bash:::-c:::-:::" (REQUIRED)
- Result 2 documents btt object API: getVariable, setVariable, triggerNamed, triggerNamedAsync, call, log, plus properties triggerUUID, triggerName, presetPath, runsInsideBetterTouchTool
- Two script execution modes: "Separate process" (crash-isolated via BetterTouchToolSwiftScriptRunner.xpc) and "Inside BetterTouchTool" (direct app access, no timeout)
- Command exited with code 0 and returned no error

## Concepts
- BetterTouchTool BTTPredefinedActionType
- BTTShellTaskActionConfig
- MCP tools/call run_javascript
- btt object scripting API

## Files
- `http://127.0.0.1:64832/mcp`

_Importance: 5 · Confidence: 1_
