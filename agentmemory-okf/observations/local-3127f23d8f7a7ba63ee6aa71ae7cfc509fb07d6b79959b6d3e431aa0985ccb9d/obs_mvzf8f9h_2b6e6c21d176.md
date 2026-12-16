---
type: discovery
title: Skill Discovery: macos-integrations
description: Overview of Apple/macOS local integration capabilities
resource: agentmemory://observation/obs_mvzf8f9h_2b6e6c21d176
tags: ["macOS automation", "Apple ecosystem integration", "BlueBubbles gateway", "launchd plists", "computer-use", "mode-based service manager pattern", "rumps", "discovery"]
timestamp: 2026-11-02T15:36:05.955001+00:00
source: agentmemory
session_id: local-3127f23d8f7a7ba63ee6aa71ae7cfc509fb07d6b79959b6d3e431aa0985ccb9d
importance: 5
confidence: 1
---
# Summary

The user inspected the macos-integrations skill, revealing a comprehensive suite of tools for interacting with the Apple ecosystem. This includes critical troubleshooting info for BlueBubbles and Launchd, as well as automation patterns for menu bar apps and desktop control.

## Facts
- Covers iMessage/SMS via imsg CLI and BlueBubbles gateway API.
- Includes Apple Notes (memo CLI), Reminders (remindctl/osascript), and FindMy.
- Supports macOS Launchd for background services and computer-use for desktop automation.
- BlueBubbles gateway has two known issues: IPv4/IPv6 webhook binding and Tahoe self-answering loops.
- Launchd pitfalls include emoji titles, symlink file writing, and SIGTERM issues with GUI apps.
- Menu bar apps are built using the rumps Python library with a mode-based service manager pattern.

## Concepts
- macOS automation
- Apple ecosystem integration
- BlueBubbles gateway
- launchd plists
- computer-use
- mode-based service manager pattern
- rumps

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

_Importance: 5 · Confidence: 1_
