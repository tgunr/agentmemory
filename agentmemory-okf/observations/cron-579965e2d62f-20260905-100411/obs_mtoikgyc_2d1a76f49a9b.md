---
type: discovery
title: Skill Discovery: macos-integrations
description: Overview of Apple/macOS ecosystem integration capabilities
resource: agentmemory://observation/obs_mtoikgyc_2d1a76f49a9b
tags: ["macOS automation", "BlueBubbles gateway", "Launchd plists", "Computer Use", "rumps library", "mode-based service manager pattern", "discovery"]
timestamp: 2026-09-05T15:04:34.259025+00:00
source: agentmemory
session_id: cron_579965e2d62f_20260905_100411
importance: 7
confidence: 1
---
# Summary

The agent discovered the `macos-integrations` skill, which contains detailed documentation for controlling various macOS services and Apple ecosystem tools. This includes critical troubleshooting for BlueBubbles and Launchd, as well as capabilities for background desktop automation and menu bar app development.

## Facts
- Provides access to iMessage/SMS via `imsg` CLI and BlueBubbles gateway.
- Includes management of Apple Notes (`memo` CLI), Reminders (`remindctl`/`osascript`), and FindMy device tracking.
- Supports macOS Launchd service management with documented pitfalls like symlink `write_file` failures and emoji menu bar rendering issues.
- Enables background desktop automation via macOS Computer Use (mouse/keyboard/screenshots).
- BlueBubbles gateway integration includes a critical "self-answering loop" risk on macOS Tahoe and IPv4/IPv6 webhook binding traps.
- Supports building menu bar apps using the `rumps` Python library and a YAML-defined mode-based service manager pattern.

## Concepts
- macOS automation
- BlueBubbles gateway
- Launchd plists
- Computer Use
- rumps library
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

_Importance: 7 · Confidence: 1_
