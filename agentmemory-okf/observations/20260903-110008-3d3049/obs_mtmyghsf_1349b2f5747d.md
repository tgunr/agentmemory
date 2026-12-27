---
type: CommandRun
title: MCP run_javascript retrieves BetterTouchTool trigger config
description: curl POST to local MCP server at 127.0.0.1:64832/mcp
resource: agentmemory://observation/obs_mtmyghsf_1349b2f5747d
tags: ["MCP server", "BetterTouchTool", "run_javascript", "kilo.ai", "commandrun"]
timestamp: 2026-09-04T12:53:50.220762+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

A curl request was sent to the local MCP server running on port 64832, invoking run_javascript to query BetterTouchTool trigger metadata. The response returned the full trigger configuration for a menubar item linked to kilo.ai, including an action that opens https://app.kilo.ai/credits and a shell script that reads kilo_usage_status.txt. This confirms the MCP-to-BTT integration is operational and surfaced the trigger's actionable payload.

## Facts
- MCP session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Called run_javascript to fetch trigger via ai.get_trigger_json for UUID 8D84F1AD-D8A5-4EF8-88B6-6A5F968245E5
- Returned BetterTouchTool trigger config: type 681 (Menubar Item: ), preset Default, belongs to app Global
- Trigger action UUID 69B137EE-38D3-4FB8-B8D9-E4001DF8EE4A opens URL https://app.kilo.ai/credits
- Shell script config references /Users/davec/.hermes/scripts/kilo_usage_status.txt, update interval 30s
- Command completed successfully, exit code 0

## Concepts
- MCP server
- BetterTouchTool
- run_javascript
- kilo.ai

## Files
- `/Users/davec/.hermes/scripts/kilo_usage_status.txt`

_Importance: 4 · Confidence: 1_
