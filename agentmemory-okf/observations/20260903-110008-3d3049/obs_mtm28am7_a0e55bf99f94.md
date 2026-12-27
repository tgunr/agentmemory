---
type: CommandRun
title: Searched BetterTouchTool documentation for BTTScriptType enum values via MCP
description: curl POST to local MCP server on port 64832 calling run_javascript
resource: agentmemory://observation/obs_mtm28am7_a0e55bf99f94
tags: ["BetterTouchTool scripting", "BTTScriptType enum", "MCP protocol", "BetterTouchTool ドキュメント検索", "commandrun"]
timestamp: 2026-09-03T21:51:39.962947+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

A terminal curl command was executed against a local MCP server to run a JavaScript function that searched BetterTouchTool documentation for BTTScriptType enum values. The search returned 5 results confirming that BTTScriptType 0 is AppleScript, 1 is JavaScript, and 5 is Swift, along with related scripting parameters like BTTScriptLocation and BTTPredefinedActionType values 252/253 for JavaScript execution modes.

## Facts
- Session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- MCP endpoint: http://127.0.0.1:64832/mcp, method: tools/call, tool: run_javascript, id: 96
- Search query: BTTScriptType values enum shell script javascript applescript
- Found 5 results; BTTScriptType 0 = AppleScript, 1 = JavaScript, 5 = Swift
- Documentation URLs: https://docs.folivora.ai/docs/actions/action-definitions and https://docs.folivora.ai/docs/scripting/overview
- BTT supports scripting via JavaScript (recommended as of BTT 3.333), AppleScript, Swift (new in BTT 6.755), btt:// URL scheme, integrated webserver, OSC

## Concepts
- BetterTouchTool scripting
- BTTScriptType enum
- MCP protocol
- BetterTouchTool ドキュメント検索

_Importance: 5 · Confidence: 1_
