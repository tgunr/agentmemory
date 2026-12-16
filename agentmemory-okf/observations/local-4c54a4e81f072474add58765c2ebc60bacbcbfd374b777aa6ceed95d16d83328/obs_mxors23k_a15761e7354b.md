---
type: discovery
title: Skill Discovery: macos-integrations
description: Overview of macOS and Apple ecosystem integration capabilities
resource: agentmemory://observation/obs_mxors23k_a15761e7354b
tags: ["macOS automation", "BlueBubbles gateway", "Launchd plists", "Apple ecosystem integrations", "Time Machine troubleshooting", "iMessage CLI", "discovery"]
timestamp: 2026-12-15T14:01:14.144014+00:00
source: agentmemory
session_id: local-4c54a4e81f072474add58765c2ebc60bacbcbfd374b777aa6ceed95d16d83328
importance: 5
confidence: 1
---
# Summary

The agent retrieved the 'macos-integrations' skill definition, which serves as a central directory for interacting with Apple services on macOS. This includes specific technical documentation for iMessage, BlueBubbles, Apple Notes, Reminders, FindMy, Launchd, and Time Machine.

## Facts
- Provides access to iMessage (via imsg CLI), Apple Notes (memo CLI), Apple Reminders (remindctl/osascript), and FindMy.
- Includes BlueBubbles gateway integration for programmatic iMessage access via localhost:1234.
- Documents macOS Launchd service management and Time Machine backup troubleshooting.
- Identified critical BlueBubbles risks: IPv4/IPv6 webhook binding traps and the macOS Tahoe self-answering loop.
- Identified Launchd pitfalls: emoji menu bar rendering, symlink write failures, and SIGTERM behavior for GUI apps.

## Concepts
- macOS automation
- BlueBubbles gateway
- Launchd plists
- Apple ecosystem integrations
- Time Machine troubleshooting
- iMessage CLI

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
