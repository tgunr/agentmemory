---
type: CommandRun
title: Updated BTT TouchBar trigger via MCP run_javascript
description: Set shell script to "echo HELLO456" on trigger 8D84F1AD...
resource: agentmemory://observation/obs_mtn00z08_cef619e9b9b4
tags: ["BetterTouchTool trigger update", "MCP server tool call", "TouchBar shell script", "commandrun"]
timestamp: 2026-09-04T13:37:45.268523+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

A curl request to the local MCP server executed JavaScript that updated a BetterTouchTool TouchBar trigger's shell script configuration. The trigger was successfully updated to run "echo HELLO456" every 5 seconds.

## Facts
- Command called MCP server at 127.0.0.1:64832 with session ID 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Invoked run_javascript tool to call ai.update_btt_trigger with UUID 8D84F1AD-D8A5-4EF8-88B6-6A5F968245E5
- Updated trigger config: BTTTouchBarShellScriptString="echo HELLO456", BTTTouchBarScriptUpdateInterval=5, BTTTouchBarOnlyShowIcon=0, BTTTouchBarAppleScriptStringRunOnInit=1, BTTScriptType=1
- Result: updatedTrigger UUID returned, isError false

## Concepts
- BetterTouchTool trigger update
- MCP server tool call
- TouchBar shell script

_Importance: 4 · Confidence: 1_
