---
type: CommandRun
title: MCP run_javascript fetch of menubar docs returns 404
description: curl POST to local MCP server attempting web_fetch of Folivora docs
resource: agentmemory://observation/obs_mtmzbbnd_c7594655e26b
tags: ["HTTP 404", "web_fetch", "MCP protocol", "API documentation", "commandrun"]
timestamp: 2026-09-04T13:17:48.595651+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to invoke an MCP tool (run_javascript) that attempted to web_fetch the Folivora menubar scripting documentation. The fetch returned an HTTP 404, indicating the documentation page does not exist at the requested path. The command itself completed successfully with exit code 0.

## Facts
- Command: curl POST to http://127.0.0.1:64832/mcp with Mcp-Session-Id 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- MCP method: tools/call, tool: run_javascript, id: 235
- Target URL fetched: https://docs.folivora.ai/docs/scripting/menubar
- Result: Error: HTTP error: 404
- Exit code: 0, no stderr error

## Concepts
- HTTP 404
- web_fetch
- MCP protocol
- API documentation

## Files
- `http://127.0.0.1:64832/mcp`

_Importance: 3 · Confidence: 1_
