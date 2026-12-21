---
type: CommandRun
title: MCP run_javascript call fails with missing item_name parameter
description: Terminal curl to local MCP server on port 64832
resource: agentmemory://observation/obs_mtm17l51_abab65f53ecf
tags: ["MCP protocol", "JavaScript execution", "menubar item search", "API parameter validation", "commandrun"]
timestamp: 2026-09-03T21:23:07.331261+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

A terminal curl command sent an MCP tools/call request to a local server on port 64832. The request invoked run_javascript to execute ai.find_menubar_item with a query for "Kilo Usage Meter", but the server responded with an error that the required parameter item_name was missing.

## Facts
- Session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- MCP endpoint: http://127.0.0.1:64832/mcp
- Called tool: run_javascript via tools/call with id 21
- JS function called ai.find_menubar_item({query: "Kilo Usage Meter"})
- Server returned error: Missing required parameter: item_name
- Command exit code: 0

## Concepts
- MCP protocol
- JavaScript execution
- menubar item search
- API parameter validation

_Importance: 4 · Confidence: 1_
