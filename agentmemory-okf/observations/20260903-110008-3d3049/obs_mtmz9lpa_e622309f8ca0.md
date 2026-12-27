---
type: CommandRun
title: Query BTT action definitions via MCP run_javascript
description: POST to localhost:64832/mcp with session ID and JSON-RPC tool call
resource: agentmemory://observation/obs_mtmz9lpa_e622309f8ca0
tags: ["MCP protocol", "BetterTouchTool", "action-definitions.mdx", "BTTScriptType", "JavaScript execution via MCP", "commandrun"]
timestamp: 2026-09-04T13:16:28.316020+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

A terminal curl command sent a JSON-RPC 2.0 request to a local MCP server, invoking run_javascript to look up BetterTouchTool action definitions by type. The server returned a searchable index from action-definitions.mdx mapping action IDs to names and source line numbers, enabling parameter lookup for BTT automation.

## Facts
- Endpoint: http://127.0.0.1:64832/mcp with Mcp-Session-Id header
- MCP tool run_javascript executed JS calling ai.lookup_btt_action_definition({search: "BTTScriptType"})
- Returned index of BetterTouchTool actions from action-definitions.mdx (action_id | action_name | line_number)
- JSON-RPC 2.0 response id 228, isError: false, output truncated to 3000 chars
- Catalog includes mouse clicks, keyboard shortcuts, window management, and modifier key actions

## Concepts
- MCP protocol
- BetterTouchTool
- action-definitions.mdx
- BTTScriptType
- JavaScript execution via MCP

## Files
- `action-definitions.mdx`

_Importance: 4 · Confidence: 1_
