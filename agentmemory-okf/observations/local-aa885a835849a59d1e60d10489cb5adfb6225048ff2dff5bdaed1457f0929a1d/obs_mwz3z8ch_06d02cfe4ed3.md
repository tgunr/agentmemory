---
type: discovery
title: Discovery of macOS-Integrations Skill
description: Overview of Apple ecosystem integration capabilities
resource: agentmemory://observation/obs_mwz3z8ch_06d02cfe4ed3
tags: ["macOS automation", "BlueBubbles API", "Launchd plists", "rumps Python library", "macOS Computer Use", "Apple ecosystem integrations", "discovery"]
timestamp: 2026-11-27T15:00:43.649932+00:00
source: agentmemory
session_id: local-aa885a835849a59d1e60d10489cb5adfb6225048ff2dff5bdaed1457f0929a1d
importance: 6
confidence: 1
---
# Summary

The user queried the 'macos-integrations' skill, revealing a comprehensive suite of tools for interacting with the Apple ecosystem. This includes iMessage via BlueBubbles, Apple Notes, Reminders, FindMy, and Launchd service management, along with specific technical pitfalls to avoid.

## Facts
- iMessage access via `imsg` CLI and BlueBubbles server API (localhost:1234).
- BlueBubbles gateway requires `BLUEBUBBLES_WEBHOOK_HOST` to be set to LAN IPv4 to avoid IPv6 bind traps.
- Tahoe macOS issue: potential self-answering loops in Hermes if `helper_connected=false`.
- Apple Notes managed via `memo` CLI; Reminders via `remindctl` or `osascript`.
- Launchd services management includes pitfalls like invisible emoji menu bar titles and symlink `write_file` failures.
- Menu bar apps can be built using the `rumps` Python library with a mode-based service manager pattern.
- macOS Computer Use allows background desktop control (mouse/keyboard) without stealing focus.

## Concepts
- macOS automation
- BlueBubbles API
- Launchd plists
- rumps Python library
- macOS Computer Use
- Apple ecosystem integrations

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
