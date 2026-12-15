---
type: discovery
title: Skill Discovery: macOS & Apple Integrations
description: Overview of available macOS automation and Apple ecosystem tools
resource: agentmemory://observation/obs_mxneh5w8_b0fdffeaa3e9
tags: ["macOS automation", "Apple ecosystem integration", "BlueBubbles gateway", "Launchd services", "APFS purgeable space", "macOS Tahoe SIP", "discovery"]
timestamp: 2026-12-14T15:01:04.664589+00:00
source: agentmemory
session_id: local-efa78cb7be9c882def454e61961c8b88944842ae3fb64fda96911803e89664e5
importance: 5
confidence: 1
---
# Summary

The user retrieved the 'macos-integrations' skill definition, which provides a comprehensive map of tools for interacting with Apple services. This includes critical troubleshooting info for BlueBubbles, Apple Notes, Reminders, FindMy, Launchd, and Time Machine.

## Facts
- iMessage/SMS managed via `imsg` CLI; requires Full Disk Access.
- BlueBubbles Gateway allows programmatic iMessage access via localhost:1234.
- BlueBubbles landmines: IPv4/IPv6 webhook bind trap and Tahoe self-answering loops.
- Apple Notes managed via `memo` CLI; Reminders via `remindctl` or `osascript`.
- Launchd management includes pitfalls regarding volume symlinks and emoji menu bar titles.
- Time Machine troubleshooting covers APFS purgeable-space discrepancies and SMB destination issues.

## Concepts
- macOS automation
- Apple ecosystem integration
- BlueBubbles gateway
- Launchd services
- APFS purgeable space
- macOS Tahoe SIP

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
