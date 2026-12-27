---
type: Error
title: MCP run_javascript call failed: missing required parameter "json"
description: Updating BTT trigger F79EF3C3-39DC-46A1-96A0-3E9161DAD278 via ai.update_btt_trigger
resource: agentmemory://observation/obs_mtm1qpcp_d9869b2ac036
tags: ["BetterTouchTool trigger update", "MCP tools/call parameter validation", "missing required parameter json", "error"]
timestamp: 2026-09-03T21:37:59.252383+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

A JavaScript function sent through the MCP server tried to update a BetterTouchTool trigger's configuration but failed because ai.update_btt_trigger requires a "json" parameter that was not provided. The trigger target was F79EF3C3-39DC-46A1-96A0-3E9161DAD278 and the intended config was a TouchBar shell-script trigger showing kilo usage status. The curl itself succeeded; the error originated from the tool's parameter validation.

## Facts
- curl POST to http://127.0.0.1:64832/mcp with Mcp-Session-Id 8372295C-0BBD-4C82-8381-A49E9DACC0BA returned HTTP success (exit_code 0)
- Tool invoked: run_javascript; function attempted ai.update_btt_trigger with uuid and trigger_config parameters
- Trigger config included BTTTouchBar settings: font size 12, icon-only 0, shell script "cat ~/.hermes/scripts/kilo_usage_status.txt 2>/dev/null || echo kilo-na", update interval 30, run on init 1
- API error response: "Missing required parameter: json"
- The update_btt_trigger function appears to require a "json" parameter rather than (or in addition to) "uuid"/"trigger_config"

## Concepts
- BetterTouchTool trigger update
- MCP tools/call parameter validation
- missing required parameter json

## Files
- `~/.hermes/scripts/kilo_usage_status.txt`

_Importance: 4 · Confidence: 1_
