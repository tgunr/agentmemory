---
type: CommandRun
title: MCP tool call searches for menubar item via JavaScript
description: Terminal curl to local MCP server with session 8372295C-0BBD-4C82-8381-A49E9DACC0BA
resource: agentmemory://observation/obs_mtm17qfq_ed2cfbfd2abd
tags: ["MCP protocol", "JSON-RPC", "menubar item search", "run_javascript tool", "commandrun"]
timestamp: 2026-09-03T21:23:14.195179+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

A terminal curl command was executed against a local MCP server on port 64832, calling the run_javascript tool via JSON-RPC. The JavaScript used ai.find_menubar_item to search for a menubar item named \"Kilo Usage Meter\", but no match was found, demonstrating interaction between an MCP client and local AI automation tooling.

## Facts
- Command used curl POST to http://127.0.0.1:64832/mcp with Mcp-Session-Id header
- JSON-RPC method tools/call invoked tool run_javascript (id 22)
- JavaScript executed: async function run() { const r = await ai.find_menubar_item({item_name: \"Kilo Usage Meter\"}); return JSON.stringify(r).slice(0,3000); }
- Result returned: \"No matching menubar item found\" with isError false
- Exit code 0, no error in terminal output

## Concepts
- MCP protocol
- JSON-RPC
- menubar item search
- run_javascript tool

## Files
- `http://127.0.0.1:64832/mcp`

_Importance: 4 · Confidence: 1_
