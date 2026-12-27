---
type: CommandRun
title: BTT trigger creation via MCP returns missing parameter error
description: curl POST to local MCP server calling run_javascript to create BetterTouchTool trigger
resource: agentmemory://observation/obs_mtm23foh_d76e11dc5112
tags: ["MCP protocol", "BetterTouchTool trigger", "JavaScript execution", "commandrun"]
timestamp: 2026-09-03T21:47:53.246802+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

A curl command was sent to a local MCP server on port 64832 to execute JavaScript via the run_javascript tool. The script attempted to create a BetterTouchTool touch bar trigger named "Kilo Usage" that displays kilo usage status and opens the kilo.ai credits page on click. The operation failed because the underlying tool expected a parameter named trigger_json but received json instead.

## Facts
- MCP session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Endpoint: http://127.0.0.1:64832/mcp, JSON-RPC id 85, method tools/call, tool run_javascript
- JavaScript attempted to create BetterTouchTool trigger "Kilo Usage" (BTTTriggerType: 681, class BTTTriggerTypeOtherTriggers, global, enabled)
- Trigger config: touch bar button running `cat /Users/davec/.hermes/scripts/kilo_usage_status.txt` every 60s, click action opens https://app.kilo.ai/credits
- MCP tool returned error: Missing required parameter: trigger_json
- Cause: JS passed parameter key `json` to ai.create_new_btt_trigger_from_json, but tool expects `trigger_json`
- Exit code 0, no shell-level error

## Concepts
- MCP protocol
- BetterTouchTool trigger
- JavaScript execution

## Files
- `/Users/davec/.hermes/scripts/kilo_usage_status.txt`

_Importance: 4 · Confidence: 1_
