---
type: Error
title: Command failure: cmd+space
description: Attempted keyboard shortcut without screen capture
resource: agentmemory://observation/obs_mt6y66kc_4d750edc8bbc
tags: ["computer use automation", "window context", "screen capture", "error"]
timestamp: 2026-08-24T08:01:30.294333+00:00
source: agentmemory
session_id: cron_4b310d35c4fd_20260824_030002
importance: 2
confidence: 1
---
# Summary

The attempt to use a keyboard shortcut failed because the environment requires a screen capture to identify the active window context. The system indicates that capture() must be called before sending keystrokes.

## Facts
- Action: key cmd+space
- Error message: No active window — call capture() first.
- Tool verdict: escalate

## Concepts
- computer use automation
- window context
- screen capture

_Importance: 2 · Confidence: 1_
