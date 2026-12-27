---
type: CommandRun
title: Queried BTT documentation via MCP for shell script menu bar icon
description: POST to localhost MCP server using run_javascript to search trigger definitions
resource: agentmemory://observation/obs_mtm29gea_761699ee8f40
tags: ["BetterTouchTool", "MCP server", "BTTTriggerConfig", "BTTScriptType", "shell script widget", "commandrun"]
timestamp: 2026-09-03T21:52:34.106914+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

The agent sent a curl POST request to a local BetterTouchTool MCP server to execute a JavaScript search for documentation about shell script menu bar icons. The response confirmed BTTScriptType 681 corresponds to Menu Bar Icon with Shell Script content and listed associated BTTTriggerConfig properties for configuring icons, colors, fonts, and script refresh intervals.

## Facts
- MCP endpoint: http://127.0.0.1:64832/mcp with Mcp-Session-Id header
- Searched BetterTouchTool documentation for 'BTTTouchBarAppleScriptString BTTScriptType shell script property Menu Bar Icon 681'
- Found 5 results; trigger type 681 is 'Menu Bar Icon (Shell Script content)'
- Relevant config properties: BTTTouchBarShellScriptString, BTTTouchBarAppleScriptString, BTTTouchBarScriptUpdateInterval, BTTScriptType
- Documentation source: https://docs.folivora.ai/docs/json/trigger-definitions

## Concepts
- BetterTouchTool
- MCP server
- BTTTriggerConfig
- BTTScriptType
- shell script widget

_Importance: 4 · Confidence: 1_
