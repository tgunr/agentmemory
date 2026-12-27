---
type: CommandRun
title: Updated BTT trigger via MCP run_javascript
description: MCP server on localhost:64832, session 8372295C-0BBD-4C82-8381-A49E9DACC0BA
resource: agentmemory://observation/obs_mtn1mo29_a9de63d1a301
tags: ["MCP (Model Context Protocol)", "run_javascript", "BetterTouchTool trigger (BTT trigger)", "BTTEnabled2", "commandrun"]
timestamp: 2026-09-04T14:22:37.133790+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

A curl POST was sent to a local MCP server at 127.0.0.1:64832 invoking run_javascript, which called ai.update_btt_trigger to set BTTEnabled2 to 0 for trigger UUID 8D84F1AD-D8A5-4EF8-88B6-6A5F968245E5. The operation completed successfully with no error and confirmed the trigger update.

## Facts
- MCP endpoint: http://127.0.0.1:64832/mcp
- Session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Invoked tool: run_javascript calling ai.update_btt_trigger
- Trigger UUID: 8D84F1AD-D8A5-4EF8-88B6-6A5F968245E5
- Set BTTEnabled2 to 0 (disabled)
- Result: isError false, updatedTrigger confirmed as 8D84F1AD-D8A5-4EF8-88B6-6A5F968245E5
- Exit code: 0, no error

## Concepts
- MCP (Model Context Protocol)
- run_javascript
- BetterTouchTool trigger (BTT trigger)
- BTTEnabled2

_Importance: 4 · Confidence: 1_
