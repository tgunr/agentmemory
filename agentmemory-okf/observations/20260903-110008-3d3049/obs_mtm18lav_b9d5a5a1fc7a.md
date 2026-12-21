---
type: CommandRun
title: Restart BetterTouchTool via local MCP server
description: Sent tools/call to localhost:64832 then quit/reopened BTT
resource: agentmemory://observation/obs_mtm18lav_b9d5a5a1fc7a
tags: ["MCP server", "JSON-RPC", "BetterTouchTool", "AppleScript", "localhost HTTP API", "commandrun"]
timestamp: 2026-09-03T21:23:54.186362+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

A shell script called a local MCP server on port 64832 using JSON-RPC tools/call to run JavaScript that invoked ai.get_running_apps_for_ui, then restarted BetterTouchTool by quitting it via AppleScript and reopening it. The operation finished successfully with exit code 0.

## Facts
- MCP session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- POST to http://127.0.0.1:64832/mcp with method tools/call, name run_javascript
- JavaScript invoked ai.get_running_apps_for_ui({})
- BetterTouchTool quit via osascript, waited 2s, reopened, waited 3s
- Command completed with exit code 0 and no error

## Concepts
- MCP server
- JSON-RPC
- BetterTouchTool
- AppleScript
- localhost HTTP API

_Importance: 5 · Confidence: 1_
