---
type: Observation
title: Failed cmd+space hotkey due to unresolved AX window
description: computer_use key action for window 3649 was refused for background input
resource: agentmemory://observation/obs_mt7k66r0_de8b291d13e4
tags: ["macOS accessibility AXWindows", "background input refusal", "cmd+space hotkey injection", "Space and window resolution", "observation"]
timestamp: 2026-08-24T18:17:22.089371+00:00
source: agentmemory
session_id: 20260824_131405_6c61c0
importance: 3
confidence: 1
---
# Summary

The agent tried to send cmd+space through computer_use, but background hotkey injection was refused. Window 3649 was not present in the process's current AXWindows, likely because it is on another Space or its accessibility surface is unresolved. Capture/list_windows still works, and the failure recommends using foreground action instead.

## Facts
- Attempted a cmd+space hotkey using the computer_use key action.
- Tool returned ok:false with effect:refused and error code off_space_or_ax_unresolved.
- Window 3649 was not among the process's current AXWindows, so background input was refused to prevent a sibling window from receiving it.
- Possible causes are that the window is on another Space or its AX surface is unresolved.
- Observation via capture/list_windows remains available, and the recommended action is foreground.
- Associated process PID was 89376.

## Concepts
- macOS accessibility AXWindows
- background input refusal
- cmd+space hotkey injection
- Space and window resolution

_Importance: 3 · Confidence: 1_
