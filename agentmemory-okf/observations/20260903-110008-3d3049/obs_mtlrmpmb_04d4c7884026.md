---
type: CommandRun
title: Execute run_javascript via MCP
description: Attempting to set and get an AI variable using curl
resource: agentmemory://observation/obs_mtlrmpmb_04d4c7884026
tags: ["MCP (Model Context Protocol)", "JSON-RPC", "BetterTouchTool", "tool availability", "commandrun"]
timestamp: 2026-09-03T16:54:56.814327+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

The agent attempted to use the run_javascript tool to persist a variable 'kilo_usage_display' via an MCP session. The call failed because the specific assistant currently active does not have permission or capability to use the run_javascript tool directly.

## Facts
- Command attempted to call 'run_javascript' tool via HTTP POST to local MCP server
- Targeted variable name: 'kilo_usage_display'
- Error code -32602 returned
- The tool 'run_javascript' is known to the BetterTouchTool MCP server but is unavailable for the current assistant

## Concepts
- MCP (Model Context Protocol)
- JSON-RPC
- BetterTouchTool
- tool availability

## Files
- `http://127.0.0.1:64832/mcp`

_Importance: 4 · Confidence: 1_
