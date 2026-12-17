---
type: discovery
title: Skill Discovery: macos-integrations
description: Overview of macOS and Apple ecosystem integration capabilities
resource: agentmemory://observation/obs_muuls32l_6c6e1371d951
tags: ["macOS automation", "BlueBubbles gateway", "Launchd plists", "computer-use", "rumps menu bar pattern", "mode-based service manager", "discovery"]
timestamp: 2026-10-05T02:00:47.751022+00:00
source: agentmemory
session_id: cron_579965e2d62f_20261004_210009
importance: 7
confidence: 1
---
# Summary

Discovered the 'macos-integrations' skill, which provides deep integration with macOS services. This includes specific troubleshooting steps for iMessage (BlueBubbles), Launchd service management, and background desktop automation.

## Facts
- Integrations include iMessage/SMS (via imsg CLI), Apple Notes (memo CLI), Reminders (remindctl/osascript), FindMy, and Launchd services.
- BlueBubbles gateway provides programmatic iMessage access via localhost:1234.
- BlueBubbles critical warnings: IPv4/IPv6 webhook bind trap and macOS Tahoe self-answering loop (requires sent-GUID guard).
- Launchd pitfalls: emoji titles in menu bars, write_file failures via symlinks, and SIGTERMs for GUI apps when using terminal(background=true).
- Computer Use capability allows background desktop automation (mouse/keyboard/scroll) without stealing focus.
- Menu bar apps use the 'rumps' library and follow a mode-based service manager pattern defined in YAML.

## Concepts
- macOS automation
- BlueBubbles gateway
- Launchd plists
- computer-use
- rumps menu bar pattern
- mode-based service manager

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

_Importance: 7 · Confidence: 1_
