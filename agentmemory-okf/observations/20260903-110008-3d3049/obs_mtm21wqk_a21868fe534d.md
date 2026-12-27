---
type: CommandRun
title: BTT get_trigger_json with only_matching=true
description: Retrieved matching triggers for UUID F79EF3C3-39DC-46A1-96A0-3E9161DAD278
resource: agentmemory://observation/obs_mtm21wqk_a21868fe534d
tags: ["BetterTouchTool", "MCP tools/call", "trigger JSON", "commandrun"]
timestamp: 2026-09-03T21:46:42.039772+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

A BTT MCP call retrieved triggers matching the given UUID with only_matching enabled. The result contains multiple trigger definitions from the Default preset, including a disabled window-button trigger, an Xcode-specific F1 Dash lookup shortcut, and a global right-click Mission Control trigger. Output was truncated due to size.

## Facts
- Called BTT MCP run_javascript with ai.get_trigger_json({uuid: "F79EF3C3-39DC-46A1-96A0-3E9161DAD278", only_matching: true})
- Response is a JSON array of triggers from the "Default" preset, total 86139 chars (truncated at 50000)
- Included triggers: disabled "Leftclick Green Window Button" (zoom window under cursor), Xcode F1 shortcut (trigger context menu "Lookup In Dash" with move-mouse action), right-click with modifiers (Mission Control)
- Exit code 0, no error

## Concepts
- BetterTouchTool
- MCP tools/call
- trigger JSON

## Files
- `/tmp/only_match.json`

_Importance: 4 · Confidence: 1_
