---
type: discovery
title: Skill Discovery: macos-integrations
description: Reviewing macOS and Apple ecosystem integration capabilities
resource: agentmemory://observation/obs_mx670zfj_b5ae02a63057
tags: ["macOS automation", "BlueBubbles gateway", "Launchd services", "APFS purgeable space", "macOS computer use", "discovery"]
timestamp: 2026-12-02T14:00:27.487383+00:00
source: agentmemory
session_id: local-a6d57845b8b7f8145961d6aa2ed0bb872a546be15a23eaac3f9441906972c0c0
importance: 5
confidence: 1
---
# Summary

The agent explored the 'macos-integrations' skill to understand available automation tools for the Apple ecosystem. This revealed critical technical constraints regarding BlueBubbles networking, Launchd service management, and macOS-specific automation pitfalls.

## Facts
- Integrations include iMessage (via imsg CLI/BlueBubbles), Apple Notes (memo CLI), Reminders (remindctl/osascript), FindMy, and Launchd.
- BlueBubbles Gateway requires specific handling of IPv4/IPv6 webhook binding and a sent-GUID guard to prevent infinite self-reply loops on macOS Tahoe.
- Launchd management notes: emoji titles may be invisible, volume symlinks break write_file, and background terminal tasks may SIGTERM GUI apps.
- Time Machine troubleshooting involves managing APFS purgeable-space discrepancies using tmutil.
- Computer Use capability allows background desktop driving (mouse/keyboard) without hijacking user focus.

## Concepts
- macOS automation
- BlueBubbles gateway
- Launchd services
- APFS purgeable space
- macOS computer use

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
