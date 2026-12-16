---
type: discovery
title: Skill Discovery: macos-integrations
description: Overview of macOS and Apple ecosystem integration capabilities
resource: agentmemory://observation/obs_mxhopnz1_924061bd4464
tags: ["macOS automation", "Apple ecosystem integration", "BlueBubbles gateway", "Launchd services", "Time Machine troubleshooting", "iMessage automation", "discovery"]
timestamp: 2026-12-10T15:01:00.445770+00:00
source: agentmemory
session_id: local-9e229d58c6c21624fe254843ef0d4db957b739bcc41cac13b3e3b87595614f41
importance: 5
confidence: 1
---
# Summary

The agent retrieved the 'macos-integrations' skill definition, which provides a comprehensive map of available tools for interacting with the Apple ecosystem on macOS. This includes critical troubleshooting documentation for BlueBubbles, Launchd, and Time Machine.

## Facts
- Integrations include iMessage (imsg CLI), BlueBubbles API, Apple Notes (memo CLI), Reminders (remindctl/osascript), FindMy, Launchd, and Time Machine.
- BlueBubbles gateway has two major pitfalls: IPv4/IPv6 webhook binding and a Tahoe self-answering loop.
- Launchd troubleshooting notes: emoji menu bar titles can be invisible; write_file fails via volume symlinks; terminal background mode SIGTERMs GUI apps.
- Time Machine troubleshooting covers APFS purgeable-space discrepancies and SMB destination capacity checks.

## Concepts
- macOS automation
- Apple ecosystem integration
- BlueBubbles gateway
- Launchd services
- Time Machine troubleshooting
- iMessage automation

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
