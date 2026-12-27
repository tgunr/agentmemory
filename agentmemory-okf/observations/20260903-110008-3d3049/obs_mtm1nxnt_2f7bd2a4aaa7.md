---
type: CommandRun
title: MCP trigger_menubar_item call fails with missing parameter error
description: curl POST to local MCP server on port 64832
resource: agentmemory://observation/obs_mtm1nxnt_2f7bd2a4aaa7
tags: ["MCP protocol", "JSON-RPC tools/call", "missing required parameter", "menubar item trigger", "commandrun"]
timestamp: 2026-09-03T21:35:50.052677+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 3
confidence: 1
---
# Summary

A curl command invoked the MCP tool trigger_menubar_item via JSON-RPC on a local server. The server returned an isError response because the required parameter menubar_item_path was not supplied; only uuid was provided. This indicates the tool's argument schema requires menubar_item_path in addition to uuid.

## Facts
- Session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Tool called: trigger_menubar_item with argument uuid=F79EF3C3-39DC-46A1-96A0-3E9161DAD278
- Endpoint: http://127.0.0.1:64832/mcp, method tools/call, id 51
- Response: jsonrpc 2.0 error, isError true, message "Missing required parameter: menubar_item_path"
- Exit code 0, no shell error

## Concepts
- MCP protocol
- JSON-RPC tools/call
- missing required parameter
- menubar item trigger

## Files
- `http://127.0.0.1:64832/mcp`

_Importance: 3 · Confidence: 1_
