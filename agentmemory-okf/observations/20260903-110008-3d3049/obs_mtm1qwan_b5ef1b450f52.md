---
type: Error
title: BTT trigger update failed: missing required uuid parameter
description: ai.update_btt_trigger rejected the call despite BTTUUID being supplied
resource: agentmemory://observation/obs_mtm1qwan_b5ef1b450f52
tags: ["BetterTouchTool", "MCP tool call", "BTT trigger update", "touch bar widget", "error"]
timestamp: 2026-09-03T21:38:08.250769+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

Attempted to update an existing BetterTouchTool touch bar trigger to display kilo usage status via a shell script. The MCP tool rejected the payload because it requires a top-level "uuid" parameter rather than (or in addition to) the supplied BTTUUID field.

## Facts
- curl POST to http://127.0.0.1:64832/mcp invoked tools/call with tool name run_javascript
- JS called ai.update_btt_trigger with json containing BTTUUID "F79EF3C3-39DC-46A1-96A0-3E9161DAD278"
- BTTTriggerConfig set font size 12, icon-only off, shell script "cat ~/.hermes/scripts/kilo_usage_status.txt 2>/dev/null || echo kilo-na", update interval 30s, run on init enabled
- Server returned "Error: Missing required parameter: uuid"
- HTTP exit code 0; JSON-RPC result isError false at transport level

## Concepts
- BetterTouchTool
- MCP tool call
- BTT trigger update
- touch bar widget

## Files
- `~/.hermes/scripts/kilo_usage_status.txt`

_Importance: 5 · Confidence: 1_
