---
type: discovery
title: Discovery of macos-integrations skill
description: Overview of macOS and Apple ecosystem integration capabilities
resource: agentmemory://observation/obs_mxnmrqw4_7be8946db2bd
tags: ["macOS automation", "Apple ecosystem integrations", "BlueBubbles gateway", "Launchd service management", "APFS purgeable space", "macOS Tahoe SIP", "discovery"]
timestamp: 2026-12-14T18:53:15.364217+00:00
source: agentmemory
session_id: local-801d4e1bce935ff7a939b7ce77f53f78964d5a57045128e36eee812b444a64c4
importance: 6
confidence: 1
---
# Summary

The user explored the 'macos-integrations' skill, which provides deep integration with the Apple ecosystem. This includes critical technical warnings regarding BlueBubbles connectivity, Launchd service management, and Time Machine backup diagnostics.

## Facts
- Integrations include iMessage (via imsg CLI), BlueBubbles, Apple Notes (memo CLI), Apple Reminders (remindctl/osascript), FindMy, Launchd, and Time Machine.
- BlueBubbles gateway requires `BLUEBUBBLES_WEBHOOK_HOST` set to LAN IPv4 to avoid IPv6 bind traps.
- A "self-answering loop" risk exists in BlueBubbles when `helper_connected=false`; requires sent-GUID guards.
- Launchd pitfalls: emoji menu bar titles may be invisible; `write_file` fails on volume symlinks; use LaunchAgent instead of `terminal(background=true)` for GUI apps.
- Time Machine troubleshooting covers APFS purgeable-space discrepancies and SMB destination size caps.

## Concepts
- macOS automation
- Apple ecosystem integrations
- BlueBubbles gateway
- Launchd service management
- APFS purgeable space
- macOS Tahoe SIP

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

_Importance: 6 · Confidence: 1_
