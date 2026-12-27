---
type: CommandRun
title: MCP tool definition query via run_javascript
description: Curl POST to local MCP server listing UI automation tool schemas
resource: agentmemory://observation/obs_mtmze4ut_424648aa7f8d
tags: ["MCP (Model Context Protocol)", "UI automation", "macOS window management", "JavaScript tool definitions", "commandrun"]
timestamp: 2026-09-04T13:19:59.761549+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

A terminal curl command queried a local MCP server through the run_javascript tool to retrieve definitions for UI automation tools. The response exposed schemas for window management (get, activate, set frame) and OCR capabilities, all marked javascriptOnly. This matters because it reveals the available macOS UI automation surface accessible through the MCP bridge.

## Facts
- Command used curl with Mcp-Session-Id header to http://127.0.0.1:64832/mcp
- MCP method was tools/call invoking run_javascript to query ai.getToolDefinitions({names:[\"find_ui_elements\"]})
- Returned JSON schema for multiple tools including get_windows_sorted_front_to_back, activate_window, set_window_frame, ocr_window
- Tools have accessLevel javascriptOnly and category Window & Display
- Output was truncated after approximately 3000 characters

## Concepts
- MCP (Model Context Protocol)
- UI automation
- macOS window management
- JavaScript tool definitions

## Files
- `http://127.0.0.1:64832/mcp`

_Importance: 5 · Confidence: 1_
