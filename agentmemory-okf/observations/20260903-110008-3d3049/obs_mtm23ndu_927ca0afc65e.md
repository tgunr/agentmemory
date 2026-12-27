---
type: CommandRun
title: Created BetterTouchTool trigger for Kilo Usage via MCP
description: POST to local MCP server on port 64832 using run_javascript tool
resource: agentmemory://observation/obs_mtm23ndu_927ca0afc65e
tags: ["BetterTouchTool trigger creation", "Model Context Protocol (MCP)", "run_javascript tool", "commandrun"]
timestamp: 2026-09-03T21:48:03.231280+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

A curl command posted a JSON-RPC request to a local MCP server to execute JavaScript that created a new BetterTouchTool trigger named "Kilo Usage". The trigger runs a shell script to display kilo usage status on the touch bar and opens the Kilo credits URL when activated. The operation succeeded, returning trigger UUID 8D84F1AD-D8A5-4EF8-88B6-6A5F968245E5.

## Facts
- MCP Session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Endpoint: http://127.0.0.1:64832/mcp, method: tools/call, tool: run_javascript
- Created BTT trigger UUID: 8D84F1AD-D8A5-4EF8-88B6-6A5F968245E5
- Trigger name: Kilo Usage, type: BTTTriggerTypeOtherTriggers (681), class: BTTTriggerTypeOtherTriggers
- Shell script: cat /Users/davec/.hermes/scripts/kilo_usage_status.txt, update interval: 60s
- Action: open URL https://app.kilo.ai/credits (BTTPredefinedActionType: 59)
- Execution result: isError=false, trigger successfully imported and created

## Concepts
- BetterTouchTool trigger creation
- Model Context Protocol (MCP)
- run_javascript tool

## Files
- `/Users/davec/.hermes/scripts/kilo_usage_status.txt`

_Importance: 5 · Confidence: 1_
