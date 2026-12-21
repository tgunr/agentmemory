---
type: CommandRun
title: MCP run_javascript fetches BTT trigger JSON via curl
description: POST to local MCP server at http://127.0.0.1:64832/mcp
resource: agentmemory://observation/obs_mtlrrfdu_19830e635cce
tags: ["MCP (Model Context Protocol)", "BetterTouchTool (BTT) triggers", "run_javascript tool", "offset pagination", "curl HTTP POST", "commandrun"]
timestamp: 2026-09-03T16:58:36.822507+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

A terminal curl command queried a locally running MCP server through the run_javascript tool to retrieve BetterTouchTool trigger configuration as JSON. The server returned 86,237 characters of trigger data but truncated the payload at 50,000 chars, exposing offset-based pagination for the remaining 36,237 chars. The result contains trigger metadata, predefined actions, and nested action arrays for multiple applications.

## Facts
- curl POST to http://127.0.0.1:64832/mcp with Mcp-Session-Id: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Called tools/call with tool name run_javascript, id 17, jsonrpc 2.0
- Executed JS: ai.get_trigger_json({uuid: "F79EF3C3-39DC-46A1-96A0-3E9161DAD278"}) and returned JSON.stringify(r)
- Response total 86237 chars; first 50000 returned, 36237 remaining, paginated via offset parameter
- Data is an array of BetterTouchTool trigger objects with fields: BTTUUID, BTTTriggerType, BTTTriggerTypeDescriptionReadOnly, BTTTriggerClass, BTTPredefinedActionType, BTTPredefinedActionName, BTTActionsToExecute, BTTBelongsToApp
- Sample triggers include: Leftclick Green Window Button (Zoom Window Under Cursor, type 615), Xcode F1 shortcut for Lookup In Dash (type 0), Rightclick Mission Control (type 1001), Button 3 for Trash (type 1003)
- Triggers belong to apps: Global, Xcode, Trash

## Concepts
- MCP (Model Context Protocol)
- BetterTouchTool (BTT) triggers
- run_javascript tool
- offset pagination
- curl HTTP POST

_Importance: 4 · Confidence: 1_
