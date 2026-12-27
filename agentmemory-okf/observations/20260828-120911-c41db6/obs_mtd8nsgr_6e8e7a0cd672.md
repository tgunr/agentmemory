---
type: Observation
title: Hermes desktop UI vision capture showing resume failed error
description: computer_use vision mode capture of Hermes app
resource: agentmemory://observation/obs_mtd8nsgr_6e8e7a0cd672
tags: ["desktop application UI", "screen capture", "vision analysis", "Hermes app", "session management", "error handling", "observation"]
timestamp: 2026-08-28T17:41:45.048341+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

A vision-mode screen capture of the Hermes desktop application was performed. The capture revealed a "Resume failed / session not found" error banner at the top of the interface, along with sidebar sessions, navigation menu items, and main content discussing UI changes including a bordered-chip class and gateway switcher. The screenshot was cached locally and the vision analysis was routed through auxiliary.vision.

## Facts
- App: Hermes, mode: vision, dimensions: 1456x1137, window title: Hermes
- Error banner displays "Resume failed" with subtext "session not found"
- Sidebar tabs: SESSIONS (active), BOTS, FILES, TERMINAL; yellow bar labeled "GW-MOUNT-HERE"
- Navigation menu includes New session, Capabilities, Messaging, Artifacts, Scheduled jobs, Kanban
- Sessions listed include "Show gateway switching on mini.local" and "do you have a file/folder organization skill."
- Main content discusses UI changes: bordered-chip class, gateway switcher at top-left of sidebar
- File paths reference /Applications/Hermes.app/Contents/Resources/app.asar
- File change summary: index.tsx +10 -4 lines, 1 file changed
- Screenshot saved to /Users/davec/.hermes/cache/images/computer_use_832bd69b3e274607b441c95fc2c1e6de.png
- Vision analysis routed via auxiliary.vision; 0 interactable elements detected

## Concepts
- desktop application UI
- screen capture
- vision analysis
- Hermes app
- session management
- error handling

## Files
- `/Users/davec/.hermes/cache/images/computer_use_832bd69b3e274607b441c95fc2c1e6de.png`
- `/Applications/Hermes.app/Contents/Resources/app.asar`

_Importance: 4 · Confidence: 1_
