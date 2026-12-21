---
type: Error
title: Notes app focus failed - no window found
description: computer_use focus_app action on macOS Notes app
resource: agentmemory://observation/obs_mt2xhf0s_5b3ce667ca0f
tags: ["computer_use", "app focus", "window management", "escalation", "error"]
timestamp: 2026-08-21T12:31:10.152019+00:00
source: agentmemory
session_id: 20260813_060234_69d0f6
importance: 3
confidence: 1
---
# Summary

Attempted to focus the Notes application using computer_use with raise_window set to false, but no on-screen window was found for the app. The operation failed and returned an escalation verdict, meaning the agent cannot proceed with focusing Notes until the app window is made visible or another resolution is found.

## Facts
- Tool: computer_use, action: focus_app, target app: Notes
- Input parameter raise_window: false
- Output: ok=false, verdict=escalate
- Error message: No on-screen window found for app 'Notes'
- Timestamp: 2026-08-21T12:31:10.152019+00:00

## Concepts
- computer_use
- app focus
- window management
- escalation

_Importance: 3 · Confidence: 1_
