---
type: discovery
title: Skill Discovery: macOS-Integrations
description: Overview of Apple ecosystem integration capabilities
resource: agentmemory://observation/obs_mwurhwbd_820831c08be0
tags: ["macOS automation", "BlueBubbles gateway", "Launchd plists", "Apple ecosystem integrations", "computer use", "mode-based service manager pattern", "discovery"]
timestamp: 2026-11-24T14:00:14.809937+00:00
source: agentmemory
session_id: local-09d27c47d57cd6f403f5442e37959dad290f64bb3b42858ec91279078e371731
importance: 6
confidence: 1
---
# Summary

The agent retrieved the 'macos-integrations' skill definition, revealing a wide array of capabilities for interacting with Apple services (iMessage, Notes, Reminders, FindMy, Launchd) and background macOS automation. This documentation identifies critical technical pitfalls such as webhook binding, SIP+dylib fixes, and Launchd service constraints.

## Facts
- Integrates with iMessage via imsg CLI and BlueBubbles gateway.
- BlueBubbles gateway troubleshooting involves IPv4/IPv6 webhook bind traps and macOS Tahoe self-answering loops.
- Apple Notes managed via memo CLI; Reminders via remindctl or osascript.
- Launchd management includes handling GUI app domain issues (exit 78) and volume symlink limitations.
- Includes "Computer Use" for background macOS desktop automation (mouse/keyboard/screenshot).
- Supports mode-based service management for Menu Bar apps using rumps.

## Concepts
- macOS automation
- BlueBubbles gateway
- Launchd plists
- Apple ecosystem integrations
- computer use
- mode-based service manager pattern

## Files
- `references/imessage.md`
- `references/bluebubbles-troubleshooting.md`
- `references/bluebubbles-tahoe.md`
- `references/bluebubbles-gateway.md`
- `references/apple-notes.md`
- `references/apple-reminders.md`
- `references/findmy.md`
- `references/macos-launchd.md`
- `references/macos-menubar-apps.md`
- `scripts/bluebubbles-diag.sh`
- `scripts/reminders_osascript.py`

_Importance: 6 · Confidence: 1_
