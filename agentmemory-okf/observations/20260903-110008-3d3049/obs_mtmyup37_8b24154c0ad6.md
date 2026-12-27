---
type: CommandRun
title: Queried local MCP server for BetterTouchTool trigger config via JavaScript
description: curl POST to http://127.0.0.1:64832/mcp using session 8372295C-0BBD-4C82-8381-A49E9DACC0BA
resource: agentmemory://observation/obs_mtmyup37_8b24154c0ad6
tags: ["MCP server", "BetterTouchTool", "JavaScript execution", "trigger configuration", "API query", "commandrun"]
timestamp: 2026-09-04T13:04:52.865116+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

A terminal curl command was executed against a local BetterTouchTool MCP server to run JavaScript that looks up a trigger by UUID and returns its enabled state. The query returned an empty object, meaning the specified trigger was not found or its properties were undefined. This was a read-only diagnostic call with no side effects.

## Facts
- MCP endpoint: http://127.0.0.1:64832/mcp
- Method: tools/call with run_javascript, request id 215
- Target trigger UUID: 8D84F1AD-D8A5-4EF8-88B6-6A5F968245E5
- JavaScript retrieved trigger JSON and returned BTTEnabled and BTTEnabled2 fields
- Result was empty object {}, indicating trigger not found or fields undefined
- HTTP exit code 0, no error reported

## Concepts
- MCP server
- BetterTouchTool
- JavaScript execution
- trigger configuration
- API query

_Importance: 4 · Confidence: 1_
