---
type: CommandRun
title: MCP run_javascript retrieves BetterTouchTool trigger JSON
description: POST to http://127.0.0.1:64832/mcp with MCP-Session-Id header
resource: agentmemory://observation/obs_mtm1ncnz_b834fd7e8240
tags: ["MCP protocol", "BetterTouchTool triggers", "JavaScript execution", "ai.get_trigger_json", "commandrun"]
timestamp: 2026-09-03T21:35:22.842617+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

A terminal command invoked an MCP server's run_javascript tool to fetch BetterTouchTool trigger configuration via ai.get_trigger_json for a specific trigger UUID. The response contained 86235 characters of trigger data including window management, keyboard shortcuts, and mouse triggers, saved to /tmp/kilo_trig.json.

## Facts
- MCP session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Method: tools/call with run_javascript tool
- Called ai.get_trigger_json({uuid: "F79EF3C3-39DC-46A1-96A0-3E9161DAD278"})
- Response saved to /tmp/kilo_trig.json
- Returned 86235 chars total, truncated to 50000 chars with offset indicator
- Contains BetterTouchTool triggers: Leftclick Green Window Button, keyboard shortcuts, mouse triggers, window zoom actions

## Concepts
- MCP protocol
- BetterTouchTool triggers
- JavaScript execution
- ai.get_trigger_json

## Files
- `/tmp/kilo_trig.json`

_Importance: 5 · Confidence: 1_
