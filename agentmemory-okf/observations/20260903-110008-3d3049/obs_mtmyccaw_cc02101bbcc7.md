---
type: CommandRun
title: Updated BTT trigger via MCP JavaScript execution
description: curl POST to local MCP server calling run_javascript with ai.update_btt_trigger
resource: agentmemory://observation/obs_mtmyccaw_cc02101bbcc7
tags: ["MCP protocol", "BTT trigger", "run_javascript tool", "ai.update_btt_trigger", "commandrun"]
timestamp: 2026-09-04T12:50:36.484618+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

A curl command was executed against a local MCP server on port 64832 to run JavaScript that called ai.update_btt_trigger. The function cleared the trigger type description and gesture notes for a specific trigger UUID and successfully returned confirmation that the trigger was updated.

## Facts
- Session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Endpoint: http://127.0.0.1:64832/mcp
- Method: tools/call with name run_javascript
- Trigger UUID updated: 8D84F1AD-D8A5-4EF8-88B6-6A5F968245E5
- Fields cleared: BTTTriggerTypeDescription and BTTGestureNotes set to empty strings
- Result: isError=false, updatedTrigger returned matching input UUID
- Exit code: 0, no error

## Concepts
- MCP protocol
- BTT trigger
- run_javascript tool
- ai.update_btt_trigger

## Files
- `http://127.0.0.1:64832/mcp`

_Importance: 5 · Confidence: 1_
