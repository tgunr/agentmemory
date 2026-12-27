---
type: CommandRun
title: Updated BTT touch-bar trigger via local MCP JavaScript
description: MCP run_javascript call succeeded and returned the updated trigger UUID.
resource: agentmemory://observation/obs_mtm1ybtk_237c6293d09e
tags: ["MCP JSON-RPC", "run_javascript", "BTT trigger configuration", "touch bar configuration", "commandrun"]
timestamp: 2026-09-03T21:43:54.963464+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

A terminal command invoked a local MCP server to run JavaScript that updated a BTT touch-bar trigger configuration. The update was accepted and returned the same trigger UUID. This changes the trigger's touch-bar font size, icon visibility, shell script, update interval, and init behavior.

## Facts
- Sent a curl POST with Mcp-Session-Id and JSON-RPC id 70 to http://127.0.0.1:64832/mcp using method tools/call and tool run_javascript.
- Executed JavaScript that called ai.update_btt_trigger for trigger UUID F79EF3C3-39DC-46A1-96A0-3E9161DAD278.
- Set BTTTriggerConfig fields BTTTouchBarButtonFontSize=12, BTTTouchBarOnlyShowIcon=0, BTTTouchBarShellScriptString='echo TESTSTRING123', BTTTouchBarScriptUpdateInterval=5, and BTTTouchBarAppleScriptStringRunOnInit=1.
- Response returned updatedTrigger F79EF3C3-39DC-46A1-96A0-3E9161DAD278 with isError false and command exit_code 0.

## Concepts
- MCP JSON-RPC
- run_javascript
- BTT trigger configuration
- touch bar configuration

_Importance: 5 · Confidence: 1_
