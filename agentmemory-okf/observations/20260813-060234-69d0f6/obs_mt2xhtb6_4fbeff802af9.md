---
type: discovery
title: Listed running macOS applications
description: computer_use list_apps returned process inventory
resource: agentmemory://observation/obs_mt2xhtb6_4fbeff802af9
tags: ["macOS application inventory", "process listing", "desktop automation", "discovery"]
timestamp: 2026-08-21T12:31:28.665047+00:00
source: agentmemory
session_id: 20260813_060234_69d0f6
importance: 3
confidence: 1
---
# Summary

The agent enumerated running macOS desktop applications via computer_use list_apps. Hermes is the active application, alongside development tools such as VS Code, Warp, and GitKraken, plus standard system apps. The response was truncated, so the full application inventory is not available.

## Facts
- Tool: computer_use with action list_apps at 2026-08-21T12:31:28.665047+00:00
- Active application: Hermes (bundle_id com.nousresearch.hermes, pid 4615)
- Running development tools include VS Code (pid 98550), Warp (pid 54434), iTerm2 (pid 50977), and GitKraken (pid 88564)
- System applications running: Finder (pid 53031), Mail, Notes, Reminders, iPhone Mirroring
- Output truncated after BookMacster entry; complete application list unavailable

## Concepts
- macOS application inventory
- process listing
- desktop automation

## Files
- `/Applications/Visual Studio Code.app`
- `/Applications/Warp.app`
- `/Applications/Hermes.app`
- `/Applications/GitKraken.app`

_Importance: 3 · Confidence: 1_
