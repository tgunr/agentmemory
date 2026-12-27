---
type: CommandRun
title: MCP run_javascript call fails: all.find is not a function
description: POST to http://127.0.0.1:64832/mcp with Mcp-Session-Id 8372295C-0BBD-4C82-8381-A49E9DACC0BA
resource: agentmemory://observation/obs_mtmzieh7_0e5ec4a22253
tags: ["MCP protocol", "tools/call", "run_javascript", "ai.getToolDefinitions", "commandrun"]
timestamp: 2026-09-04T13:23:18.855302+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

A terminal curl command invoked the MCP run_javascript tool to call ai.getToolDefinitions() and find the screenshot tool definition. The call returned isError:false but the JS execution threw TypeError: all.find is not a function, indicating getToolDefinitions() did not return an array-like object. This suggests the tool definitions API shape may have changed or returned unexpected data.

## Facts
- MCP endpoint: http://127.0.0.1:64832/mcp
- Session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Called tools/call method run_javascript to locate tool named "screenshot"
- ai.getToolDefinitions() returned a value without a find method, causing TypeError: all.find is not a function
- JSON-RPC id 261, isError:false but content contained the TypeError text

## Concepts
- MCP protocol
- tools/call
- run_javascript
- ai.getToolDefinitions

_Importance: 4 · Confidence: 1_
