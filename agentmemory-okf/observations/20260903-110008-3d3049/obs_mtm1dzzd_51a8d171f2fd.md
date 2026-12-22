---
type: CommandRun
title: Searched BTT documentation for menu bar script widget examples
description: curl POST to local MCP server at 127.0.0.1:64832 using run_javascript tool
resource: agentmemory://observation/obs_mtm1dzzd_51a8d171f2fd
tags: ["BetterTouchTool scripting", "BTTScriptType", "shell script widget", "MCP server", "BTTTouchBarShellScriptString", "docs.folivora.ai", "commandrun"]
timestamp: 2026-09-03T21:28:06.500440+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

A terminal command queried the local BetterTouchTool MCP server via curl to search its documentation for menu bar script widget examples involving BTTScriptType and shell scripts. The search returned 5 relevant results including trigger definitions with script configuration property tables, floating menu documentation, and a general scripting overview covering JavaScript, AppleScript, Swift, and other BTT scripting interfaces. This matters because it establishes the property names and configuration patterns needed to implement shell script menu bar widgets in BTT.

## Facts
- Sent JSON-RPC 2.0 tools/call request to http://127.0.0.1:64832/mcp with Mcp-Session-Id header
- Invoked ai.search_bettertouchtool_documentation with query "menu bar item with script widget BTTScriptType example shell"
- Search returned 5 results covering script configuration properties including BTTTouchBarShellScriptString, BTTTouchBarAppleScriptString, BTTScriptType, and BTTTouchBarScriptUpdateInterval
- Result 1 is from docs.folivora.ai/docs/json/trigger-definitions with Script Configuration table
- Result 3 is scripting overview documenting JavaScript, AppleScript, Swift, btt:// URL scheme, webserver, OSC, and npm package interfaces
- Output truncated to first 4000 characters of the search results

## Concepts
- BetterTouchTool scripting
- BTTScriptType
- shell script widget
- MCP server
- BTTTouchBarShellScriptString
- docs.folivora.ai

## Files
- `https://docs.folivora.ai/docs/json/trigger-definitions`
- `https://docs.folivora.ai/docs/floating-menus/json-ai-creation`
- `https://docs.folivora.ai/docs/scripting/overview`

_Importance: 5 · Confidence: 1_
