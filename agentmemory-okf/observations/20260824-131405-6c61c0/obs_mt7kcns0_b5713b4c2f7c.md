---
type: CommandRun
title: Click action refused due to AX window resolution failure
description: computer_use click at [410, 150] on window 6218
resource: agentmemory://observation/obs_mt7kcns0_b5713b4c2f7c
tags: ["macOS accessibility AXWindows", "computer_use background input refusal", "window focus and foreground escalation", "commandrun"]
timestamp: 2026-08-24T18:22:24.093343+00:00
source: agentmemory
session_id: 20260824_131405_6c61c0
importance: 4
confidence: 1
---
# Summary

A computer_use click action targeting window 6218 at coordinates [410, 150] was refused because the window is not among the process's current AXWindows, likely due to being on another Space or having an unresolved AX surface. Background input is blocked to prevent sibling window interference. The system recommends bringing the window to the foreground before retrying input.

## Facts
- Tool: computer_use; action: click; coordinate: [410, 150]
- Window ID: 6218; PID: 89376
- Error code: off_space_or_ax_unresolved; effect: refused
- Reason: window 6218 is not among the process's current AXWindows (another Space, or its AX surface is unresolved)
- Verdict: escalate; recommended: foreground
- Observation capture/list_windows remains available

## Concepts
- macOS accessibility AXWindows
- computer_use background input refusal
- window focus and foreground escalation

_Importance: 4 · Confidence: 1_
