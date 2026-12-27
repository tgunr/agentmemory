---
type: CommandRun
title: List foreground and background GUI apps on macOS
description: osascript query via iTerm2
resource: agentmemory://observation/obs_mta5pgvg_46c9f9745602
tags: ["macOS process enumeration", "osascript System Events", "commandrun"]
timestamp: 2026-08-26T13:55:45.960237+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 1
confidence: 1
---
# Summary

Ran an AppleScript via osascript to enumerate running GUI processes split by background-only status. Only Finder and iTerm2 are foreground apps; the rest are system background agents and widgets.

## Facts
- Foreground GUI apps: Finder, iTerm2
- Background-only GUI apps include loginwindow, universalaccessd, Dock, ControlCenter, NotificationCenter, WindowManager, and ~25 widget/agent processes
- Command exited successfully with code 0

## Concepts
- macOS process enumeration
- osascript System Events

_Importance: 1 · Confidence: 1_
