---
type: CommandRun
title: MCP run_javascript updates BTT trigger
description: POST to localhost:64832 MCP server configuring BetterTouchTool trigger
resource: agentmemory://observation/obs_mtm2c2tg_009d0f48d32f
tags: ["MCP", "BetterTouchTool", "BTT trigger", "JavaScript automation", "commandrun"]
timestamp: 2026-09-03T21:54:36.475523+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 6
confidence: 1
---
# Summary

A terminal curl command was used to call an MCP server's run_javascript tool, which updated a BetterTouchTool trigger. The trigger was configured to execute a shell script that reads kilo_usage_status.txt every 30 seconds, and the update succeeded.

## Facts
- MCP server at http://127.0.0.1:64832/mcp with session ID 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Called tools/call method "run_javascript" via curl
- JavaScript executed ai.update_btt_trigger for UUID 8D84F1AD-D8A5-4EF8-88B6-6A5F968245E5
- BTT trigger config set BTTTouchBarShellScriptString to "cat /Users/davec/.hermes/scripts/kilo_usage_status.txt"
- Trigger update interval set to 30 seconds, font size 12, icon-only mode disabled, run-on-init enabled
- Response confirmed updatedTrigger: 8D84F1AD-D8A5-4EF8-88B6-6A5F968245E5, isError: false

## Concepts
- MCP
- BetterTouchTool
- BTT trigger
- JavaScript automation

## Files
- `/Users/davec/.hermes/scripts/kilo_usage_status.txt`

_Importance: 6 · Confidence: 1_
