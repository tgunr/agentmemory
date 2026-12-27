---
type: CommandRun
title: Attempt to create standalone widget app via MCP
description: run_javascript call to ai.create_standalone_widget_app failed
resource: agentmemory://observation/obs_mtn02wvh_f85540de0f63
tags: ["MCP tool call", "widget bundle path", "standalone widget app", "commandrun"]
timestamp: 2026-09-04T13:39:15.817616+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 3
confidence: 1
---
# Summary

A curl request was sent to the local MCP server to execute JavaScript that calls ai.create_standalone_widget_app with an empty arguments object. The call failed because the required widget_bundle_path parameter was not provided.

## Facts
- MCP session ID 8372295C-0BBD-4C82-8381-A49E9DACC0BA used
- Called run_javascript tool with function invoking ai.create_standalone_widget_app({})
- Result: Error: Missing required parameter: widget_bundle_path
- HTTP endpoint: http://127.0.0.1:64832/mcp, request id 303

## Concepts
- MCP tool call
- widget bundle path
- standalone widget app

_Importance: 3 · Confidence: 1_
