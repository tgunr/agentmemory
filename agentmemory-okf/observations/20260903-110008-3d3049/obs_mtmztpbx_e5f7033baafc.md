---
type: CommandRun
title: MCP run_javascript call failed with missing parameter error
description: curl POST to local MCP server at 127.0.0.1:64832
resource: agentmemory://observation/obs_mtmztpbx_e5f7033baafc
tags: ["MCP (Model Context Protocol)", "BetterTouchTool documentation search", "API parameter mismatch", "commandrun"]
timestamp: 2026-09-04T13:32:06.138195+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 3
confidence: 1
---
# Summary

A curl POST was sent to a local MCP server to execute JavaScript that searches BetterTouchTool documentation. The call reached the server but failed because the JavaScript passed the parameter as "query" while the underlying tool expects "search_input". This indicates a parameter name mismatch between the generated JS function and the target tool's schema.

## Facts
- MCP server endpoint: http://127.0.0.1:64832/mcp
- Session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Tool invoked: run_javascript via MCP tools/call (id: 283)
- JavaScript attempted to call ai.search_bettertouchtool_documentation with parameter named "query"
- Error returned: Missing required parameter: search_input
- Search query was about shell script menu bar item result text output not showing
- curl exit code: 0, no transport-level error

## Concepts
- MCP (Model Context Protocol)
- BetterTouchTool documentation search
- API parameter mismatch

## Files
- `http://127.0.0.1:64832/mcp`

_Importance: 3 · Confidence: 1_
