---
type: discovery
title: Skill Discovery: macos-integrations
description: Overview of macOS and Apple ecosystem integrations
resource: agentmemory://observation/obs_mxkhg83i_fd932b5f8da9
tags: ["macOS automation", "BlueBubbles gateway", "Launchd plists", "Apple ecosystem integrations", "APFS purgeable-space", "discovery"]
timestamp: 2026-12-12T14:01:01.182503+00:00
source: agentmemory
session_id: local-ec10e594fafcb1eaa922ad57d9eb3c35ca34b01c639f87328d49f88cfb4201fa
importance: 7
confidence: 1
---
# Summary

The user queried the 'macos-integrations' skill, revealing a comprehensive set of tools and documentation for interacting with the Apple ecosystem. This provides critical technical context on how to manage iMessage, Launchd services, and system maintenance tasks like Time Machine backups.

## Facts
- Integrations include iMessage (imsg CLI), BlueBubbles Gateway, Apple Notes (memo CLI), Apple Reminders (remindctl/osascript), FindMy, macOS Launchd, and Time Machine.
- BlueBubbles Gateway has specific pitfalls: IPv4/IPv6 webhook binding traps and the macOS Tahoe self-answering loop.
- Launchd has known issues: emoji titles in menu bars, write_file failures via volume symlinks, and SIGTERMs when using background terminal for GUI apps.
- Time Machine troubleshooting involves managing APFS purgeable-space discrepancies and SMB destination specificities.

## Concepts
- macOS automation
- BlueBubbles gateway
- Launchd plists
- Apple ecosystem integrations
- APFS purgeable-space

## Files
- `references/imessage.md`
- `references/bluebubbles-troubleshooting.md`
- `references/bluebubbles-tahoe.md`
- `references/bluebubbles-gateway.md`
- `references/apple-notes.md`
- `references/apple-reminders.md`
- `references/findmy.md`
- `references/macos-launchd.md`
- `references/time-machine.md`
- `scripts/bluebubbles-diag.sh`
- `scripts/reminders_osascript.py`

_Importance: 7 · Confidence: 1_
