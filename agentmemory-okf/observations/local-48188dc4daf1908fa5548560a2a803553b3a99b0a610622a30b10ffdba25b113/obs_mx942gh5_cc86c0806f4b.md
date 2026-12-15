---
type: discovery
title: Skill Discovery: macos-integrations
description: Overview of Apple ecosystem and macOS system integrations
resource: agentmemory://observation/obs_mx942gh5_cc86c0806f4b
tags: ["macOS automation", "Apple ecosystem integration", "BlueBubbles gateway", "launchd service management", "APFS purgeable space", "macOS Computer Use", "discovery"]
timestamp: 2026-12-04T15:00:55.913573+00:00
source: agentmemory
session_id: local-48188dc4daf1908fa5548560a2a803553b3a99b0a610622a30b10ffdba25b113
importance: 5
confidence: 1
---
# Summary

The agent retrieved the 'macos-integrations' skill definition, revealing a comprehensive suite of tools for interacting with Apple services and macOS internals. This includes critical troubleshooting documentation for BlueBubbles, Launchd, and Time Machine to avoid common automation pitfalls.

## Facts
- Provides interfaces for iMessage (imsg CLI), Apple Notes (memo CLI), Reminders (remindctl/osascript), and FindMy.
- BlueBubbles gateway integration includes specific warnings for IPv4/IPv6 webhook binding and a "self-answering loop" risk on macOS Tahoe.
- Launchd management covers plist creation and troubleshooting common errors like exit code 78.
- Time Machine troubleshooting addresses APFS purgeable-space discrepancies and manual thinning via tmutil.
- Computer Use capability allows background desktop control (mouse/keyboard/screenshots) without seizing user focus.

## Concepts
- macOS automation
- Apple ecosystem integration
- BlueBubbles gateway
- launchd service management
- APFS purgeable space
- macOS Computer Use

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

_Importance: 5 · Confidence: 1_
