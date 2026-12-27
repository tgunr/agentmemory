---
type: CommandRun
title: MCP run_javascript trigger_menubar_item missing parameter
description: POST to local MCP server on port 64832
resource: agentmemory://observation/obs_mtmyjrmv_f285642d1494
tags: ["MCP protocol", "run_javascript", "trigger_menubar_item", "commandrun"]
timestamp: 2026-09-04T12:56:22.946135+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

A curl POST was sent to a local MCP server to execute JavaScript that triggers a menubar item by UUID. The server accepted the request and returned a successful JSON-RPC wrapper, but the embedded JavaScript failed because ai.trigger_menubar_item requires a menubar_item_path parameter that was not supplied.

## Facts
- MCP session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Endpoint: http://127.0.0.1:64832/mcp
- Called run_javascript invoking ai.trigger_menubar_item with UUID 8D84F1AD-D8A5-4EF8-88B6-6A5F968245E5
- JavaScript execution returned error: Missing required parameter: menubar_item_path
- HTTP exit code 0; JSON-RPC response id 211, isError false but content contained execution error

## Concepts
- MCP protocol
- run_javascript
- trigger_menubar_item

## Files
- `http://127.0.0.1:64832/mcp`

_Importance: 5 · Confidence: 1_
