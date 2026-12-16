---
type: discovery
title: Skill Catalog: macOS Integrations
description: Overview of Apple ecosystem integration capabilities
resource: agentmemory://observation/obs_mwp1qj8a_9432a9f93e46
tags: ["macOS automation", "BlueBubbles gateway", "Apple ecosystem integration", "launchd plist management", "rumps menu bar apps", "mode-based service manager pattern", "computer use", "discovery"]
timestamp: 2026-11-20T14:00:16.848677+00:00
source: agentmemory
session_id: local-244b193d940d413ac6ce91c2280a4f35052ef94fcff12bfbaf5f39c3a7d692ab
importance: 7
confidence: 1
---
# Summary

The user retrieved the 'macos-integrations' skill definition, revealing a wide array of capabilities including iMessage, Apple Notes, Reminders, FindMy, and Launchd management. This discovery provides critical technical constraints like the BlueBubbles webhook binding trap and Launchd symlink limitations.

## Facts
- iMessage access via `imsg` CLI and BlueBubbles gateway API (localhost:1234).
- BlueBubbles gateway has a known IPv4/IPv6 webhook bind trap; requires `BLUEBUBBLES_WEBHOOK_HOST` configuration.
- macOS Tahoe SIP+dylib fix and "self-answering loop" risk documented for BlueBubbles.
- Apple Notes managed via `memo` CLI; Reminders via `remindctl` or `osascript`.
- Launchd management involves specific pitfalls: emoji titles, symlink `write_file` failures, and exit code 78.
- Menu bar apps use `rumps` library and a YAML-defined "mode-based service manager pattern".
- Computer Use capability allows background macOS desktop control (mouse/keyboard/screenshots).

## Concepts
- macOS automation
- BlueBubbles gateway
- Apple ecosystem integration
- launchd plist management
- rumps menu bar apps
- mode-based service manager pattern
- computer use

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
- `/Volumes/alpha/sources/mode-switcher/`

_Importance: 7 · Confidence: 1_
