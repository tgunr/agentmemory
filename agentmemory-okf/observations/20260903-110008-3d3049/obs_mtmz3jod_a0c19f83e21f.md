---
type: CommandRun
title: MCP run_javascript fails: missing bundleId for BetterTouchTool
description: Local MCP server on port 64832 returned parameter error
resource: agentmemory://observation/obs_mtmz3jod_a0c19f83e21f
tags: ["MCP (Model Context Protocol)", "run_javascript tool", "ai.activate_app", "bundleId parameter", "BetterTouchTool", "JSON-RPC 2.0", "commandrun"]
timestamp: 2026-09-04T13:11:45.755477+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

A terminal curl command called the run_javascript tool on a local MCP server to activate BetterTouchTool via ai.activate_app. The request succeeded at the HTTP layer, but the JavaScript execution returned an error because activate_app requires a bundleId parameter rather than just app_name.

## Facts
- MCP server endpoint: http://127.0.0.1:64832/mcp
- Session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Tool called: run_javascript (JSON-RPC id 221)
- JavaScript invoked ai.activate_app({app_name: "BetterTouchTool"})
- Error returned: Missing required parameter: bundleId
- Shell exit code: 0, no transport error

## Concepts
- MCP (Model Context Protocol)
- run_javascript tool
- ai.activate_app
- bundleId parameter
- BetterTouchTool
- JSON-RPC 2.0

_Importance: 5 · Confidence: 1_
