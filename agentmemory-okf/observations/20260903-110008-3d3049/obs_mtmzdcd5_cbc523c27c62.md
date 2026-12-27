---
type: CommandRun
title: MCP run_javascript call returned missing process_identifier error
description: POST to http://127.0.0.1:64832/mcp with AXMenuBarItem query for BetterTouchTool
resource: agentmemory://observation/obs_mtmzdcd5_cbc523c27c62
tags: ["MCP protocol", "AXMenuBarItem", "UI automation", "accessibility API", "BetterTouchTool", "JavaScript execution via MCP", "commandrun"]
timestamp: 2026-09-04T13:19:22.839440+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

A curl POST was sent to the local MCP server to execute JavaScript that searches for menu bar items in BetterTouchTool using the accessibility API role AXMenuBarItem. The call succeeded at the transport level but the underlying ai.find_ui_elements function failed because it requires a process_identifier parameter that was not provided.

## Facts
- Session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- MCP endpoint: http://127.0.0.1:64832/mcp
- Called tool: run_javascript via JSON-RPC 2.0 (id: 242)
- JS function called ai.find_ui_elements({role: "AXMenuBarItem", app_name: "BetterTouchTool"})
- Error returned: Missing required parameter: process_identifier
- Command exit code: 0, no stderr

## Concepts
- MCP protocol
- AXMenuBarItem
- UI automation
- accessibility API
- BetterTouchTool
- JavaScript execution via MCP

## Files
- `http://127.0.0.1:64832/mcp`

_Importance: 5 · Confidence: 1_
