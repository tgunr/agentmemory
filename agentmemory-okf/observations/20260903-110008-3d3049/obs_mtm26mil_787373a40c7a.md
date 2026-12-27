---
type: CommandRun
title: MCP search for menubar item "Kilo Usage" returned no match
description: curl POST to local MCP server at http://127.0.0.1:64832/mcp
resource: agentmemory://observation/obs_mtm26mil_787373a40c7a
tags: ["MCP", "menubar item search", "JSON-RPC", "curl", "Kilo Usage", "commandrun"]
timestamp: 2026-09-03T21:50:22.071719+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 2
confidence: 1
---
# Summary

The agent called a local MCP server over JSON-RPC via curl to locate a menubar item named "Kilo Usage". The server responded successfully but reported that no matching item exists, meaning the requested menu entry is not present in the current application state.

## Facts
- HTTP POST to http://127.0.0.1:64832/mcp with header Mcp-Session-Id: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- JSON-RPC method tools/call, id 91, tool name find_menubar_item, argument item_name: "Kilo Usage"
- Result: isError=false, content text "No matching menubar item found"
- Exit code 0, no error

## Concepts
- MCP
- menubar item search
- JSON-RPC
- curl
- Kilo Usage

_Importance: 2 · Confidence: 1_
