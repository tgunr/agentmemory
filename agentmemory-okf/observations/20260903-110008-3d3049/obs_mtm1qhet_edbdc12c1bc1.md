---
type: Error
title: BTT trigger update failed: wrong tool name "update_trigger"
description: Attempted to update touch bar trigger F79EF3C3 via MCP run_javascript
resource: agentmemory://observation/obs_mtm1qhet_edbdc12c1bc1
tags: ["BetterTouchTool trigger update", "MCP tool naming", "run_javascript", "error"]
timestamp: 2026-09-03T21:37:48.962896+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

The MCP run_javascript call failed because the JavaScript referenced ai.update_trigger, which is not a valid tool name. The correct available tool is update_btt_trigger. The trigger payload itself was valid (UUID F79EF3C3-39DC-46A1-96A0-3E9161DAD278, type 681, shell script catting kilo_usage_status.txt every 30 seconds).

## Facts
- Command posted to MCP endpoint http://127.0.0.1:64832/mcp with session 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- JavaScript called ai.update_trigger({uuid, trigger_json}) to update trigger UUID F79EF3C3-39DC-46A1-96A0-3E9161DAD278
- Error returned: "Tool 'update_trigger' is not available in this chat configuration"
- Available tool is named "update_btt_trigger", not "update_trigger"
- Trigger config included BTTTouchBarShellScriptString reading ~/.hermes/scripts/kilo_usage_status.txt with 30s update interval

## Concepts
- BetterTouchTool trigger update
- MCP tool naming
- run_javascript

## Files
- `~/.hermes/scripts/kilo_usage_status.txt`

_Importance: 4 · Confidence: 1_
