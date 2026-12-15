---
type: Error
title: Vision capture failed due to missing window_id
description: Attempted vision capture via computer_use tool
resource: agentmemory://observation/obs_mt7kgxzq_68bdfefb3aad
tags: ["computer use", "vision capture", "process identification", "error"]
timestamp: 2026-08-24T18:25:43.954278+00:00
source: agentmemory
session_id: 20260824_131405_6c61c0
importance: 3
confidence: 1
---
# Summary

The attempt to capture a screenshot using vision mode failed because only the PID was provided. The tool requires both a PID and a window_id to successfully target and capture a specific application window.

## Facts
- Tool action: capture (mode: vision)
- Target PID: 1323
- Error message: capture targeting requires both pid and window_id
- Resulted in 0x0 resolution and no elements detected

## Concepts
- computer use
- vision capture
- process identification

_Importance: 3 · Confidence: 1_
