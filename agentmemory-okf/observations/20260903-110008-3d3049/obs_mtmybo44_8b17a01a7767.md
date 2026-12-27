---
type: CommandRun
title: Query BetterTouchTool triggers via MCP run_javascript
description: curl POST to localhost MCP server executing JS to fetch trigger JSON by UUID
resource: agentmemory://observation/obs_mtmybo44_8b17a01a7767
tags: ["MCP (Model Context Protocol)", "BetterTouchTool", "run_javascript", "trigger JSON", "commandrun"]
timestamp: 2026-09-04T12:50:05.135880+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

A terminal curl command posted a JSON-RPC request to a local MCP server, executing a JavaScript function that called ai.get_trigger_json for a specific BetterTouchTool trigger UUID. The response returned a large JSON array of trigger definitions (87567 chars total) but was truncated at 50000 chars, indicating more data is available via pagination with offset 50000. The data includes trigger configurations, actions, and metadata for multiple triggers belonging to apps like Safari and Global.

## Facts
- Session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Target trigger UUID: 8D84F1AD-D8A5-4EF8-88B6-6A5F968245E5 (Kilo Usage)
- MCP endpoint: http://127.0.0.1:64832/mcp, method tools/call with run_javascript
- Response: 87567 total chars, first 50000 returned, 37567 remaining; offset 50000 needed for more
- Returned data includes BTT triggers with actions, e.g., Open URL https://app.kilo.ai/credits and shell script cat /Users/davec/.hermes/scripts/kilo_usage_status.txt

## Concepts
- MCP (Model Context Protocol)
- BetterTouchTool
- run_javascript
- trigger JSON

## Files
- `http://127.0.0.1:64832/mcp`

_Importance: 5 · Confidence: 1_
