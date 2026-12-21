---
type: Observation
title: Screen capture of Finder window "logs" via SOM
description: computer_use capture mode som
resource: agentmemory://observation/obs_mt7ke92e_80ba20d9206c
tags: ["computer_use", "SOM (Screen Object Model)", "macOS Accessibility API", "observation"]
timestamp: 2026-08-24T18:23:38.335805+00:00
source: agentmemory
session_id: 20260824_131405_6c61c0
importance: 2
confidence: 1
---
# Summary

The agent performed a SOM screen capture through computer_use, observing a Finder window titled "logs" containing a sidebar outline with rows, cells, and an Eject button. The observation provides accessibility tree metadata for potential UI interaction but was truncated.

## Facts
- Tool computer_use invoked with action capture and mode som
- Captured app: Finder, window title: logs, size 920x946
- UI tree includes AXWindow, AXOutline sidebar, multiple AXRow and AXCell elements
- An AXButton labeled "Eject" is present in the view
- Output was truncated after index 43

## Concepts
- computer_use
- SOM (Screen Object Model)
- macOS Accessibility API

_Importance: 2 · Confidence: 1_
