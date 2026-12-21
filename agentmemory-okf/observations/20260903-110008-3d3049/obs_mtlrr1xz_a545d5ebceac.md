---
type: CommandRun
title: MCP run_javascript call fails due to missing search_input parameter
description: curl POST to local MCP server invoking ai.search_bettertouchtool_documentation
resource: agentmemory://observation/obs_mtlrr1xz_a545d5ebceac
tags: ["MCP (Model Context Protocol)", "run_javascript tool", "BetterTouchTool documentation search", "parameter name mismatch", "commandrun"]
timestamp: 2026-09-03T16:58:19.413501+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

A curl POST to the local MCP server executed a JavaScript function via the run_javascript tool. The function attempted to call ai.search_bettertouchtool_documentation with a query parameter, but the tool requires search_input instead, resulting in an isError response. This indicates a parameter name mismatch between the JavaScript caller and the MCP tool definition.

## Facts
- Session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- MCP endpoint: http://127.0.0.1:64832/mcp, method tools/call, tool name run_javascript
- JavaScript called ai.search_bettertouchtool_documentation({query: "create_new_btt_trigger_from_json menu bar icon parent_uuid"})
- Error returned: Missing required parameter: search_input
- The tool expects parameter name search_input, not query
- Shell exit code: 0, no transport-level error

## Concepts
- MCP (Model Context Protocol)
- run_javascript tool
- BetterTouchTool documentation search
- parameter name mismatch

_Importance: 4 · Confidence: 1_
