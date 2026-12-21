---
type: CommandRun
title: Queried BetterTouchTool action definitions via MCP for open URL action
description: Local MCP server on port 64832 searched BTT actions for 'open URL in default browser'
resource: agentmemory://observation/obs_mtlrqonh_80ba0b1a6598
tags: ["BetterTouchTool", "MCP (Model Context Protocol)", "BTT action definitions", "BTTPredefinedActionType", "run_javascript", "commandrun"]
timestamp: 2026-09-03T16:58:02.187026+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

A curl POST request was sent to a local MCP server on port 64832 to execute JavaScript searching BetterTouchTool action definitions. The query "open URL in default browser" found 5 results, identifying the Open URL action (type 59) which supports opening URLs in the default or a specific browser like Safari. This provides the action schema needed to automate URL opening via BTT.

## Facts
- Session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- MCP endpoint: http://127.0.0.1:64832/mcp using tools/call with run_javascript
- Search query: 'open URL in default browser' returned 5 results
- Primary result: Open URL action (BTTPredefinedActionType: 59) with parameters BTTOpenURL, BTTOpenURLBrowser, BTTOpenURLTerminalCommand
- Example: opens https://folivora.ai in com.apple.Safari
- Documentation: https://docs.folivora.ai/docs/actions/action-definitions/
- Other results include Change Default Browser (492), Open Finder (10), Open Selected Folder with App (176), Open Finder Selection with Specific App (157)
- Exit code: 0, no error

## Concepts
- BetterTouchTool
- MCP (Model Context Protocol)
- BTT action definitions
- BTTPredefinedActionType
- run_javascript

## Files
- `https://docs.folivora.ai/docs/actions/action-definitions/`

_Importance: 5 · Confidence: 1_
