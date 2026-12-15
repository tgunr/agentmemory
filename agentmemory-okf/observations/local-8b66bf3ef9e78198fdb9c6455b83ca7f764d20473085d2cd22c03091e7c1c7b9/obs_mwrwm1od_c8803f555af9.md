---
type: discovery
title: View macOS Integrations Skill
description: Capability overview for Apple ecosystem integrations
resource: agentmemory://observation/obs_mwrwm1od_c8803f555af9
tags: ["macOS automation", "BlueBubbles gateway", "launchd plist management", "Apple ecosystem integration", "mode-based service manager pattern", "rumps library", "discovery"]
timestamp: 2026-11-22T14:00:07.919268+00:00
source: agentmemory
session_id: local-8b66bf3ef9e78198fdb9c6455b83ca7f764d20473085d2cd22c03091e7c1c7b9
importance: 7
confidence: 1
---
# Summary

The agent discovered the 'macos-integrations' skill, which provides a comprehensive suite of tools for interacting with the Apple ecosystem. This includes critical technical warnings regarding BlueBubbles connectivity, Launchd service management, and menu bar app development patterns.

## Facts
- Integrations include iMessage (via imsg CLI), Apple Notes (via memo CLI), Reminders (via osascript), and FindMy.
- BlueBubbles gateway support includes specific troubleshooting for auth, IPv4/IPv6 webhook binding, and a "Tahoe self-answering loop" mitigation.
- macOS Launchd management includes known issues with emoji titles, symlink write failures, and SIGTERMs in background terminals.
- Supports macOS Menu Bar apps via 'rumps' using a YAML-defined 'mode-based service manager pattern'.
- Provides 'Computer Use' capability for background desktop control (mouse/keyboard/screenshots).

## Concepts
- macOS automation
- BlueBubbles gateway
- launchd plist management
- Apple ecosystem integration
- mode-based service manager pattern
- rumps library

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
- `references/bettertouchtool-ai.md`
- `scripts/bluebubbles-diag.sh`
- `scripts/reminders_osascript.py`

_Importance: 7 · Confidence: 1_
