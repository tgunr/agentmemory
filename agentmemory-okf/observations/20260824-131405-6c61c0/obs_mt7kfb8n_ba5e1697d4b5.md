---
type: Error
title: Click coordinate out of bounds
description: Attempted click at (336, 235) failed due to window size constraints
resource: agentmemory://observation/obs_mt7kfb8n_ba5e1697d4b5
tags: ["coordinate mismatch", "window bounds", "UI automation error", "error"]
timestamp: 2026-08-24T18:24:27.812753+00:00
source: agentmemory
session_id: 20260824_131405_6c61c0
importance: 3
confidence: 1
---
# Summary

A mouse click action failed because the specified coordinates fell outside the current window dimensions. This error requires a synchronization update of the window state before attempting further interactions.

## Facts
- Target coordinate (336, 235) is outside the active window frame (460x183)
- The tool execution failed with 'background delivery refused'
- System suggests re-reading coordinates from a fresh get_window_state screenshot

## Concepts
- coordinate mismatch
- window bounds
- UI automation error

_Importance: 3 · Confidence: 1_
