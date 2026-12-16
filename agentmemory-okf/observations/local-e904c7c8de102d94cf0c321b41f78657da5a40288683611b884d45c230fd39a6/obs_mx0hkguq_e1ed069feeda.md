---
type: discovery
title: Skill Discovery: macOS Integrations
description: Overview of Apple ecosystem and macOS service integrations
resource: agentmemory://observation/obs_mx0hkguq_e1ed069feeda
tags: ["macOS automation", "Apple ecosystem integration", "BlueBubbles gateway", "launchd plists", "macOS Computer Use", "APFS purgeable space", "discovery"]
timestamp: 2026-11-28T14:08:55.634181+00:00
source: agentmemory
session_id: local-e904c7c8de102d94cf0c321b41f78657da5a40288683611b884d45c230fd39a6
importance: 5
confidence: 1
---
# Summary

The user queried the 'macos-integrations' skill, revealing a comprehensive suite of tools for interacting with the Apple ecosystem. This includes iMessage, Notes, Reminders, FindMy, Launchd, and Time Machine, along with specific technical pitfalls like webhook binding and SIP+dylib fixes for macOS Tahoe.

## Facts
- iMessage/SMS integration via `imsg` CLI (requires Full Disk Access).
- BlueBubbles Gateway provides programmatic iMessage access via localhost:1234.
- BlueBubbles critical issues: IPv4/IPv6 webhook binding traps and macOS Tahoe self-answering loops.
- Apple Notes managed via `memo` CLI; Apple Reminders via `remindctl` or `osascript`.
- FindMy supports device and AirTag tracking via location queries.
- macOS Launchd management covers plist creation and common pitfalls like symlink `write_file` failures.
- Time Machine troubleshooting covers APFS purgeable-space discrepancies and `tmutil` usage.
- macOS Computer Use allows background desktop driving (mouse/keyboard) without stealing focus.

## Concepts
- macOS automation
- Apple ecosystem integration
- BlueBubbles gateway
- launchd plists
- macOS Computer Use
- APFS purgeable space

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
