---
type: CommandRun
title: Click action refused: target window not in current AX Space
description: computer_use click at [722, 287] targeting window 6139
resource: agentmemory://observation/obs_mt7j9zw1_03fcfee124ce
tags: ["macOS Accessibility (AX) windows", "background input refusal", "Space/window focus", "computer_use", "commandrun"]
timestamp: 2026-08-24T17:52:20.206752+00:00
source: agentmemory
session_id: 20260824_114925_3323cb
importance: 5
confidence: 1
---
# Summary

A click at coordinate [722, 287] was refused because window 6139 is not among the process's current Accessibility (AX) windows, likely residing on another macOS Space or having an unresolved AX surface. Background input is blocked to prevent sibling windows from receiving it, so the agent must foreground the target window before interaction can proceed.

## Facts
- Action: click at coordinate [722, 287] via computer_use
- Result: ok=false, effect=refused, code=off_space_or_ax_unresolved
- Window ID 6139 is not among the process's current AXWindows (another Space, or AX surface unresolved)
- PID: 28610
- Background input refused so a sibling window cannot receive it
- Escalation recommended: foreground the window
- Verdict: decision=escalate, recommended=foreground

## Concepts
- macOS Accessibility (AX) windows
- background input refusal
- Space/window focus
- computer_use

_Importance: 5 · Confidence: 1_
