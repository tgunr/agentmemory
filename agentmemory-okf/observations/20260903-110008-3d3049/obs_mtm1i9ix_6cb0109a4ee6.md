---
type: CommandRun
title: MCP run_javascript call fails: refresh_widget tool unavailable
description: curl POST to local MCP server at 127.0.0.1:64832/mcp
resource: agentmemory://observation/obs_mtm1i9ix_6cb0109a4ee6
tags: ["MCP protocol", "tools/call", "run_javascript", "BetterTouchTool", "widget refresh", "commandrun"]
timestamp: 2026-09-03T21:31:25.491661+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

A curl request was sent to a local MCP server to execute JavaScript calling ai.refresh_widget() for a specific widget UUID. The MCP server responded that refresh_widget is not available in this chat configuration, though the curl command itself succeeded (exit code 0). The response enumerated all currently available tools, indicating a capability mismatch rather than a network or authentication failure.

## Facts
- Session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Called tools/call method with run_javascript, targeting widget UUID F79EF3C3-39DC-46A1-96A0-3E9161DAD278
- Error returned: Tool 'refresh_widget' is not available in this chat configuration
- curl exit code: 0, no shell error
- Response included full list of available MCP tools (e.g., screenshot_window, run_shell_script, run_javascript, get_trigger_json, etc.)

## Concepts
- MCP protocol
- tools/call
- run_javascript
- BetterTouchTool
- widget refresh

## Files
- `http://127.0.0.1:64832/mcp`

_Importance: 4 · Confidence: 1_
