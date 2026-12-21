---
type: Observation
title: Computer use click via accessibility route
description: Background element pressed at coordinates 677, 605
resource: agentmemory://observation/obs_mt31q2nm_84634d7facd5
tags: ["computer use", "accessibility (AX)", "hit-testing", "UI interaction verification", "background delivery", "observation"]
timestamp: 2026-08-21T14:29:52.494115+00:00
source: agentmemory
session_id: 20260821_082405_638042
importance: 3
confidence: 1
---
# Summary

A computer-use click at coordinates 677,605 was routed through accessibility and reported as pressing the background element. The tool marked the effect unverifiable, so the click should be rechecked against fresh UI state. This matters because a successful tool response alone does not confirm the click had the intended visible effect.

## Facts
- A computer_use click action was performed at coordinate [677, 605] and returned ok: true.
- The interaction was delivered in background mode through the accessibility (AX) route.
- The tool reported that PX hit-test pressed the background element via AX.
- The effect is marked unverifiable, and the verdict requires verifying fresh state.

## Concepts
- computer use
- accessibility (AX)
- hit-testing
- UI interaction verification
- background delivery

_Importance: 3 · Confidence: 1_
