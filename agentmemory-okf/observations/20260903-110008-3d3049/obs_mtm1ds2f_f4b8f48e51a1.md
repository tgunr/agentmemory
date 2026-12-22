---
type: CommandRun
title: MCP documentation search for BTT TouchBar script output issue
description: curl POST to local MCP server running JavaScript search_bettertouchtool_documentation
resource: agentmemory://observation/obs_mtm1ds2f_f4b8f48e51a1
tags: ["BetterTouchTool documentation search", "BTTTouchBarShellScriptString", "MCP tools/call run_javascript", "BetterTouchTool trigger definitions", "commandrun"]
timestamp: 2026-09-03T21:27:56.243077+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

Executed a curl command against a local MCP server to run JavaScript that searches BetterTouchTool documentation. The search returned 5 relevant results about TouchBar widget configuration, shell script properties, and floating menu scripting, providing context for troubleshooting menu bar icon script output not updating.

## Facts
- Session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Target endpoint: http://127.0.0.1:64832/mcp
- Method: tools/call with run_javascript, id 32
- Search query: "BTTTouchBarShellScriptString menu bar icon script output not updating title"
- Found 5 results covering trigger-definitions and floating-menus scripting docs
- Key properties identified: BTTTouchBarShellScriptString, BTTTouchBarScriptUpdateInterval, BTTTouchBarItemIconType, BTTScriptType
- Documentation URL referenced: https://docs.folivora.ai/docs/json/trigger-definitions

## Concepts
- BetterTouchTool documentation search
- BTTTouchBarShellScriptString
- MCP tools/call run_javascript
- BetterTouchTool trigger definitions

## Files
- `http://127.0.0.1:64832/mcp`

_Importance: 4 · Confidence: 1_
