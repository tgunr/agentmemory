---
type: Error
title: MCP tool call failed: get_variable_value unavailable
description: Attempted to retrieve variable via curl to BetterTouchTool MCP
resource: agentmemory://observation/obs_mtlrm9k5_2ecc420a105f
tags: ["MCP (Model Context Protocol)", "JSON-RPC", "BetterTouchTool", "tool accessibility", "BetterTouchTool MCP", "error"]
timestamp: 2026-09-03T16:54:36.000570+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

The attempt to call the BetterTouchTool MCP tool 'get_variable_value' via a direct JSON-RPC request failed. The server indicates that the tool is restricted to specific assistants, suggesting a JavaScript-based approach instead.

## Facts
- Command: curl POST to http://127.0.0.1:64832/mcp
- Tool requested: get_variable_value
- Error message: Tool is known to MCP server but not available for the currently active assistant
- Suggested workaround: use run_javascript with ai.get_variable_value(...)

## Concepts
- MCP (Model Context Protocol)
- JSON-RPC
- BetterTouchTool
- tool accessibility
- BetterTouchTool MCP

_Importance: 4 · Confidence: 1_
