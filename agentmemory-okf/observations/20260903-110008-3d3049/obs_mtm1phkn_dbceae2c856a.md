---
type: CommandRun
title: Searched BetterTouchTool documentation for BTTScriptType via MCP
description: curl POST to localhost:64832/mcp using run_javascript tool
resource: agentmemory://observation/obs_mtm1phkn_dbceae2c856a
tags: ["BetterTouchTool BTTScriptType", "BTT widget script configuration", "MCP server API communication", "BetterTouchTool ドキュメント検索", "commandrun"]
timestamp: 2026-09-03T21:37:02.515055+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

Queried the local MCP server's BetterTouchTool documentation search to identify the meaning and usage of BTTScriptType for shell script/AppleScript widgets. The result confirms BTTScriptType is a numeric script type identifier used in widget script configuration, with supporting documentation on BTT's scripting interfaces and trigger definitions.

## Facts
- Session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- MCP endpoint: http://127.0.0.1:64832/mcp, method: tools/call, tool: run_javascript
- Search query: "BTTScriptType shell script apple script widget identifier"
- Found 5 results; Result 2 documents BTTScriptType as a Number property ("Script type identifier", default 0) in Script Configuration for widget items
- Relevant documentation URLs: docs.folivora.ai/docs/scripting and docs.folivora.ai/docs/json/trigger-definitions
- BTT supports scripting via JavaScript, AppleScript, Swift, btt:// URL scheme, webserver, OSC, and Node.js/TypeScript npm package

## Concepts
- BetterTouchTool BTTScriptType
- BTT widget script configuration
- MCP server API communication
- BetterTouchTool ドキュメント検索

## Files
- `http://127.0.0.1:64832/mcp`

_Importance: 4 · Confidence: 1_
