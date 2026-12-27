---
type: CommandRun
title: BTT trigger JSON retrieved via MCP JavaScript execution
description: Queried BetterTouchTool triggers through local MCP server at port 64832
resource: agentmemory://observation/obs_mtm1hwwu_da2bad3abecc
tags: ["BetterTouchTool triggers", "MCP server", "JSON-RPC", "run_javascript", "commandrun"]
timestamp: 2026-09-03T21:31:09.139019+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

A terminal curl command posted a JSON-RPC request to a local MCP server on port 64832, executing JavaScript to retrieve BetterTouchTool trigger configuration for preset F79EF3C3-39DC-46A1-96A0-3E9161DAD278. The response contained 86235 characters of trigger definitions including UUIDs, action types, modifier keys, and application bindings, though output was truncated at 50000 characters.

## Facts
- Session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- MCP endpoint: http://127.0.0.1:64832/mcp
- JSON-RPC method: tools/call with run_javascript, id 39
- Target preset UUID: F79EF3C3-39DC-46A1-96A0-3E9161DAD278
- Response size: 86235 chars total, truncated at 50000 chars with 36235 remaining
- Sample trigger types include: 615 (Leftclick Green Window Button), 0 (KeyboardShortcut), 1001 (Rightclick), 1003 (Button 3), 624 (KeySequence)
- Triggers belong to apps: Global, Xcode, Safari, Trash

## Concepts
- BetterTouchTool triggers
- MCP server
- JSON-RPC
- run_javascript

## Files
- `http://127.0.0.1:64832/mcp`

_Importance: 5 · Confidence: 1_
