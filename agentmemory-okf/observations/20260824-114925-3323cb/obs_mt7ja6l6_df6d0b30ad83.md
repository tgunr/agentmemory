---
type: CommandRun
title: computer_use click at [722, 287]
description: Foreground CGEvent click, effect unverifiable, verify fresh state
resource: agentmemory://observation/obs_mt7ja6l6_df6d0b30ad83
tags: ["computer_use", "foreground CGEvent", "unverifiable effect", "state verification", "commandrun"]
timestamp: 2026-08-24T17:52:28.886647+00:00
source: agentmemory
session_id: 20260824_114925_3323cb
importance: 3
confidence: 1
---
# Summary

A computer_use tool performed a foreground click at screen coordinates [722, 287], posting the input to pid 28610. The system reported the effect as unverifiable since it was not driver-verified, requiring a screenshot to confirm the resulting state. The verdict mandates fresh state verification before any further action.

## Facts
- Click action at coordinates [722, 287] via computer_use tool
- Delivered as foreground CGEvent to pid 28610 via global_input route
- Effect marked unverifiable — not driver-verified, requires screenshot confirmation
- Verdict: verify_fresh_state before proceeding

## Concepts
- computer_use
- foreground CGEvent
- unverifiable effect
- state verification

_Importance: 3 · Confidence: 1_
