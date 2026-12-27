---
type: Error
title: computer_use click refused: element outside target window
description: Click on element 5 rejected for window 14622
resource: agentmemory://observation/obs_mtdar86c_143e144f2c7f
tags: ["computer_use", "element_outside_target_window", "window state validation", "error"]
timestamp: 2026-08-28T18:40:24.610625+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

A computer_use click targeting element 5 was refused because the element could not be verified as belonging to window 14622. The system returned error code element_outside_target_window and recommended taking a fresh get_window_state snapshot before re-addressing the element. The agent should react directly to the refusal signal rather than assuming behavior based on the application being Electron or Chromium.

## Facts
- Tool: computer_use, action: click, element: 5
- Result: ok=false, effect=refused
- Error code: element_outside_target_window
- Window ID: 14622, PID: 45917
- Reason: element could not be proven to belong to window 14622
- Recommended recovery: take fresh get_window_state snapshot, then re-address element
- Verdict: escalate; do not infer recovery path from Electron/Chromium app type

## Concepts
- computer_use
- element_outside_target_window
- window state validation

_Importance: 5 · Confidence: 1_
