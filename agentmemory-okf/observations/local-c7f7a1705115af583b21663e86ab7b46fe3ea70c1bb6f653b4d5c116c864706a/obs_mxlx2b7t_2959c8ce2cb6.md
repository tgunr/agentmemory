---
type: discovery
title: Skill Discovery: macOS & Apple Integrations
description: Overview of macOS ecosystem automation capabilities
resource: agentmemory://observation/obs_mxlx2b7t_2959c8ce2cb6
tags: ["macOS automation", "Apple ecosystem integration", "BlueBubbles gateway", "launchd service management", "Time Machine troubleshooting", "TCC permissions", "discovery"]
timestamp: 2026-12-13T14:05:52.073528+00:00
source: agentmemory
session_id: local-c7f7a1705115af583b21663e86ab7b46fe3ea70c1bb6f653b4d5c116c864706a
importance: 5
confidence: 1
---
# Summary

The user retrieved the documentation for the `macos-integrations` skill. This skill provides a comprehensive suite of tools for interacting with Apple ecosystem services like iMessage, Notes, Reminders, and macOS system services like Launchd and Time Machine.

## Facts
- iMessage/SMS accessible via `imsg` CLI (requires Full Disk Access).
- BlueBubbles Gateway provides programmatic iMessage access via localhost:1234.
- BlueBubbles critical pitfalls: IPv4/IPv6 webhook bind traps and Tahoe self-answering loops.
- Apple Notes managed via `memo` CLI; Reminders via `remindctl` or `osascript`.
- Launchd management involves plist creation and troubleshooting `launchctl bootstrap` exit 78.
- Time Machine troubleshooting covers APFS purgeable-space discrepancies and SMB destination constraints.

## Concepts
- macOS automation
- Apple ecosystem integration
- BlueBubbles gateway
- launchd service management
- Time Machine troubleshooting
- TCC permissions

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
