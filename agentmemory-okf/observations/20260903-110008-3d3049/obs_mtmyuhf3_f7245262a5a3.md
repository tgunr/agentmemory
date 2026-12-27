---
type: CommandRun
title: MCP menubar search for "Kilo" returned no match
description: curl POST to local MCP server on port 64832 executing run_javascript
resource: agentmemory://observation/obs_mtmyuhf3_f7245262a5a3
tags: ["MCP protocol", "menubar search", "JavaScript execution via MCP", "local API testing", "commandrun"]
timestamp: 2026-09-04T13:04:42.922795+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 3
confidence: 1
---
# Summary

A curl POST was sent to a local MCP server to run JavaScript that searches for a menubar item named "Kilo". The search returned no matching item, meaning the target UI element is absent or named differently. The command completed successfully despite the negative search result.

## Facts
- Session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Endpoint: http://127.0.0.1:64832/mcp
- Method: tools/call with tool name run_javascript
- Searched for menubar item named "Kilo"
- Result: "No matching menubar item found"
- JSON-RPC id: 214, exit code: 0, no error

## Concepts
- MCP protocol
- menubar search
- JavaScript execution via MCP
- local API testing

_Importance: 3 · Confidence: 1_
