---
type: CommandRun
title: MCP find_menubar_item call fails with missing item_name parameter
description: Local MCP server at 127.0.0.1:64832/mcp via curl
resource: agentmemory://observation/obs_mtmzj5wm_c2b4cda05e43
tags: ["MCP (Model Context Protocol)", "JSON-RPC 2.0", "menubar automation", "API parameter validation", "commandrun"]
timestamp: 2026-09-04T13:23:54.321485+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

A curl command was executed to invoke the MCP tool find_menubar_item on a locally running MCP server. The call failed because the tool requires an item_name parameter, but only search_text was provided. This indicates a parameter mismatch between the caller and the MCP tool definition.

## Facts
- MCP server running at http://127.0.0.1:64832/mcp
- Called tool find_menubar_item with argument search_text: "Kilo"
- Error response: Missing required parameter: item_name
- Session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- JSON-RPC 2.0 request id: 264, isError: true
- Exit code: 0, no stderr error

## Concepts
- MCP (Model Context Protocol)
- JSON-RPC 2.0
- menubar automation
- API parameter validation

## Files
- `http://127.0.0.1:64832/mcp`

_Importance: 4 · Confidence: 1_
