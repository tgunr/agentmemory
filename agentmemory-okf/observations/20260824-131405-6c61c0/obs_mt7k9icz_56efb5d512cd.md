---
type: Error
title: Background key press refused: AX window unresolved
description: computer_use key action on window 6218 rejected (off_space_or_ax_unresolved)
resource: agentmemory://observation/obs_mt7k9icz_56efb5d512cd
tags: ["computer_use", "AXWindows", "background input refusal", "accessibility", "macOS Spaces", "error"]
timestamp: 2026-08-24T18:19:57.104335+00:00
source: agentmemory
session_id: 20260824_131405_6c61c0
importance: 4
confidence: 1
---
# Summary

A computer_use key press (return) targeting window 6218 was refused because the window is not among the process's current AXWindows, likely because it resides on another Space or its Accessibility surface is unresolved. Background input is blocked to prevent a sibling window from receiving it, and the verdict recommends escalating to foreground. The capture/list_windows observation remains available as an alternative.

## Facts
- Tool: computer_use, action: key, keys: return
- Error code: off_space_or_ax_unresolved; effect: refused
- Window ID: 6218; PID: 89376; window not among the process's current AXWindows
- Reason: window on another Space or AX surface unresolved; background input refused so a sibling window cannot receive it
- Verdict: escalate; recommended action: foreground
- Observation capture/list_windows remains available

## Concepts
- computer_use
- AXWindows
- background input refusal
- accessibility
- macOS Spaces

_Importance: 4 · Confidence: 1_
