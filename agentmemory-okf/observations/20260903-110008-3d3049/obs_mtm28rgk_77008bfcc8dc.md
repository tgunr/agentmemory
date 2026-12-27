---
type: CommandRun
title: Searched BetterTouchTool documentation for shell script type values
description: POST to local MCP server at 127.0.0.1:64832 via run_javascript
resource: agentmemory://observation/obs_mtm28rgk_77008bfcc8dc
tags: ["BetterTouchTool scripting", "BTTScriptType", "MCP server", "documentation search", "commandrun"]
timestamp: 2026-09-03T21:52:01.791040+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

A terminal command invoked the local MCP server's run_javascript tool to search BetterTouchTool documentation for shell script type values. The search returned documentation on action definitions covering BTTScriptType values (0 for AppleScript, 5 for Swift), script locations, and Swift execution modes, clarifying how scripting is configured in BetterTouchTool.

## Facts
- Terminal command sent a JSON-RPC tools/call (id 98) to http://127.0.0.1:64832/mcp with Mcp-Session-Id header
- JavaScript function called ai.search_bettertouchtool_documentation with query "Shell Script Type value BTTScriptType 2 shell bash sh"
- Search returned 5 results from docs.folivora.ai/docs/actions/action-definitions
- BTTScriptType 5 = Swift source code; BTTScriptType 0 = AppleScript; BTTScriptLocation 0 = inline, 1 = preset file, 2/3 = external file
- Swift scripts run in separate process (default, crash-isolated, timeoutable) or inside BetterTouchTool (fast, no timeout, crashes can affect app)
- Swift action uses BTTPredefinedActionType 691 with BTTAdditionalActionData containing BTTScriptString, BTTScriptType, BTTScriptLocation

## Concepts
- BetterTouchTool scripting
- BTTScriptType
- MCP server
- documentation search

## Files
- `http://127.0.0.1:64832/mcp`

_Importance: 4 · Confidence: 1_
