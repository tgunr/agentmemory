---
type: CommandRun
title: MCP find_ui_elements returns missing process_identifier error
description: curl POST to local MCP server running JavaScript via ai.find_ui_elements
resource: agentmemory://observation/obs_mtmzdnc1_83798b5fc553
tags: ["MCP (Model Context Protocol)", "ai.find_ui_elements", "BetterTouchTool accessibility", "AXMenuBarItem", "commandrun"]
timestamp: 2026-09-04T13:19:37.054874+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

A curl command was sent to a local MCP server to execute JavaScript that searches for BetterTouchTool menu bar items using ai.find_ui_elements. The JSON-RPC response reported that process_identifier is missing even though it was included in the arguments, indicating a parameter schema or forwarding issue between the MCP tool caller and the underlying accessibility function. This is a runtime diagnostic, not a code change.

## Facts
- Session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Endpoint: http://127.0.0.1:64832/mcp, method tools/call with run_javascript
- JavaScript called ai.find_ui_elements with role AXMenuBarItem and process_identifier com.hegenberg.bettertouchtool-setapp
- Response error: Missing required parameter: process_identifier, success: false
- HTTP exit code 0; no shell-level error

## Concepts
- MCP (Model Context Protocol)
- ai.find_ui_elements
- BetterTouchTool accessibility
- AXMenuBarItem

_Importance: 4 · Confidence: 1_
