---
type: CommandRun
title: Queried BetterTouchTool action definitions via local MCP server
description: curl POST to http://127.0.0.1:64832/mcp executing run_javascript
resource: agentmemory://observation/obs_mtlrqb00_088cfe7da8e0
tags: ["BetterTouchTool", "Model Context Protocol (MCP)", "run_javascript", "action-definitions.mdx", "commandrun"]
timestamp: 2026-09-03T16:57:44.491430+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

A terminal curl command was issued to a local MCP server to run JavaScript that looked up BetterTouchTool action definitions matching "open url in browser". The server returned a textual index from action-definitions.mdx mapping action IDs, names, and source line numbers across mouse, keyboard, window, and modifier action categories. The command completed successfully with exit code 0.

## Facts
- MCP endpoint: http://127.0.0.1:64832/mcp with Mcp-Session-Id header
- Tool invoked: run_javascript via tools/call method (jsonrpc 2.0, id 12)
- JavaScript called ai.lookup_btt_action_definition with query "open url in browser"
- Result: BetterTouchTool Action Definitions Index from action-definitions.mdx
- Index lists action_id | action_name | line_number entries (e.g., 3 | Left Click | L54)
- Covered categories: mouse clicks, drags, keyboard shortcuts, window management, modifier keys
- Exit code 0, no error returned

## Concepts
- BetterTouchTool
- Model Context Protocol (MCP)
- run_javascript
- action-definitions.mdx

## Files
- `action-definitions.mdx`

_Importance: 5 · Confidence: 1_
