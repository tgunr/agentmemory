---
type: Error
title: Background input refused for cmd+q on window 6139
description: computer_use key action blocked by macOS accessibility AXWindows mismatch
resource: agentmemory://observation/obs_mt7kbjzh_da8ae0caa37e
tags: ["macOS accessibility API", "AXWindows", "off_space_or_ax_unresolved", "background input restriction", "error"]
timestamp: 2026-08-24T18:21:32.522623+00:00
source: agentmemory
session_id: 20260824_131405_6c61c0
importance: 5
confidence: 1
---
# Summary

A post_tool_call observation recorded that sending cmd+q to a background macOS window (ID 6139, PID 28610) was refused because the window is not among the process's current AXWindows, likely due to being on another Space or having an unresolved accessibility surface. The system recommends foregrounding the window before retrying input.

## Facts
- Tool: computer_use, action: key, keys: cmd+q
- Result: ok=false, effect=refused, verdict=escalate/recommended=foreground
- Error code: off_space_or_ax_unresolved
- Reason: window 6139 is not among the process's current AXWindows (another Space, or its AX surface is unresolved)
- PID: 28610, Window ID: 6139
- Observation capture/list_windows remains available as alternative

## Concepts
- macOS accessibility API
- AXWindows
- off_space_or_ax_unresolved
- background input restriction

## Files
- `computer_use tool`

_Importance: 5 · Confidence: 1_
