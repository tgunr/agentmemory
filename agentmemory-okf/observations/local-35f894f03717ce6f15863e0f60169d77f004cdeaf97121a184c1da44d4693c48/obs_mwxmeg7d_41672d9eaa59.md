---
type: discovery
title: Skill Discovery: macOS Integrations
description: Overview of Apple ecosystem and macOS system integrations
resource: agentmemory://observation/obs_mwxmeg7d_41672d9eaa59
tags: ["macOS integrations", "BlueBubbles API", "launchd services", "Apple Reminders automation", "macOS computer use", "rumps python library", "launchd plist", "discovery"]
timestamp: 2026-11-26T14:00:54.409698+00:00
source: agentmemory
session_id: local-35f894f03717ce6f15863e0f60169d77f004cdeaf97121a184c1da44d4693c48
importance: 6
confidence: 1
---
# Summary

Discovered the 'macos-integrations' skill documentation, which outlines capabilities for interacting with iMessage, Apple Notes, Reminders, FindMy, and Launchd. It highlights critical technical pitfalls regarding BlueBubbles webhook binding, macOS Tahoe loops, and Launchd service management.

## Facts
- iMessage access via `imsg` CLI and BlueBubbles server API (localhost:1234).
- BlueBubbles webhook trap: must set `BLUEBUBBLES_WEBHOOK_HOST` to LAN IPv4 to avoid silent inbound failure.
- BlueBubbles Tahoe risk: self-answering loop when `helper_connected=false`; requires sent-GUID guards.
- Apple Notes managed via `memo` CLI; Reminders via `remindctl` or `osascript`.
- Launchd service pitfall: `write_file` fails through volume symlinks; use terminal/heredoc instead.
- Launchd service pitfall: `terminal(background=true)` sends SIGTERMs to GUI apps; use LaunchAgent instead.
- Menu bar apps can be built using the `rumps` Python library with a mode-based service manager pattern.

## Concepts
- macOS integrations
- BlueBubbles API
- launchd services
- Apple Reminders automation
- macOS computer use
- rumps python library
- launchd plist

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
