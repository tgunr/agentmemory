---
type: Error
title: Screen capture failed: Google Chrome window not found
description: computer_use capture in vision mode could not locate app window
resource: agentmemory://observation/obs_mti5fztb_29fdaf1fca9d
tags: ["computer_use", "screen capture", "app discovery", "error"]
timestamp: 2026-09-01T04:10:33.357738+00:00
source: agentmemory
session_id: 20260831_230733_628f7a
importance: 3
confidence: 1
---
# Summary

The vision capture attempt failed because no window matched the app name "Google Chrome". The tool suggests using list_apps to discover correct app names or bundle IDs, especially on macOS where names may be localized.

## Facts
- Tool: computer_use, action: capture, mode: vision
- Target app: Google Chrome
- Result: no on-screen window matched app='Google Chrome'
- Suggested fix: call list_apps to see available app names or bundle IDs
- Note: macOS reports localized names; some Linux/Qt apps only resolve via list_apps metadata

## Concepts
- computer_use
- screen capture
- app discovery

_Importance: 3 · Confidence: 1_
