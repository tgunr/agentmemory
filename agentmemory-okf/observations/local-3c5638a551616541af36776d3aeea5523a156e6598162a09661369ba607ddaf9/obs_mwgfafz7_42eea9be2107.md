---
type: discovery
title: Skill Discovery: macos-integrations
description: Overview of macOS and Apple ecosystem automation capabilities
resource: agentmemory://observation/obs_mwgfafz7_42eea9be2107
tags: ["macOS automation", "BlueBubbles gateway", "launchd services", "computer use", "rumps menu bar apps", "Apple ecosystem integration", "discovery"]
timestamp: 2026-11-14T13:09:45.064923+00:00
source: agentmemory
session_id: local-3c5638a551616541af36776d3aeea5523a156e6598162a09661369ba607ddaf9
importance: 5
confidence: 1
---
# Summary

The user queried the 'macos-integrations' skill to understand available automation capabilities on macOS. The skill covers everything from iMessage and Notes to low-level launchd service management and background computer use.

## Facts
- Provides integration for iMessage/SMS via imsg CLI and BlueBubbles gateway.
- Includes Apple Notes (memo CLI), Reminders (remindctl/osascript), and FindMy tracking.
- Supports macOS background services via launchd and menu bar apps via rumps.
- Features "Computer Use" for background desktop automation (mouse/keyboard/screenshots).
- Identified critical BlueBubbles traps: IPv4/IPv6 webhook binding and macOS Tahoe self-answering loops.
- Launchd pitfalls: symlink write failures, SIGTERM issues with background terminal, and invisible emoji titles.

## Concepts
- macOS automation
- BlueBubbles gateway
- launchd services
- computer use
- rumps menu bar apps
- Apple ecosystem integration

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
