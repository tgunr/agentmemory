---
type: Error
title: Failed Notes app capture - window not found
description: computer_use capture action with app=Notes, mode=som
resource: agentmemory://observation/obs_mt2xi57b_63c3a7290e2d
tags: ["computer_use", "screen capture", "macOS app localization", "SOM mode", "error"]
timestamp: 2026-08-21T12:31:44.085067+00:00
source: agentmemory
session_id: 20260813_060234_69d0f6
importance: 3
confidence: 1
---
# Summary

Attempted to capture the Notes application screen using computer_use in SOM mode, but no matching window was found on screen. The system returned zero interactable elements and advised using list_apps to discover available app names or bundle IDs, noting that macOS uses localized names.

## Facts
- Action: capture, app: Notes, mode: som
- Result: no on-screen window matched app='Notes'
- Window dimensions: 0x0, total_elements: 0
- macOS reports localized app names (e.g. Japanese '\u8a08\u7b97\u6a5f' instead of 'Calculator')
- Suggested remedy: call list_apps to see available app names or bundle IDs

## Concepts
- computer_use
- screen capture
- macOS app localization
- SOM mode

_Importance: 3 · Confidence: 1_
