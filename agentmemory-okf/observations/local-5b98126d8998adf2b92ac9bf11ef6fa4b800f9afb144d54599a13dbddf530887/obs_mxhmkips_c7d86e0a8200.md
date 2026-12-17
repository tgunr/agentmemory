---
type: discovery
title: Skill Discovery: macos-integrations
description: Overview of macOS and Apple ecosystem integration capabilities
resource: agentmemory://observation/obs_mxhmkips_c7d86e0a8200
tags: ["macOS automation", "BlueBubbles gateway", "Apple ecosystem integration", "launchd services", "iMessage automation", "APFS purgeable space", "discovery"]
timestamp: 2026-12-10T14:01:01.120014+00:00
source: agentmemory
session_id: local-5b98126d8998adf2b92ac9bf11ef6fa4b800f9afb144d54599a13dbddf530887
importance: 5
confidence: 1
---
# Summary

The agent retrieved the documentation for the 'macos-integrations' skill. This provides a roadmap for interacting with Apple services like iMessage, Notes, Reminders, and macOS system services like Launchd and Time Machine, including critical troubleshooting steps for known edge cases.

## Facts
- iMessage/SMS access via `imsg` CLI; requires Full Disk Access.
- BlueBubbles gateway integration via localhost:1234; includes specific troubleshooting for Tahoe SIP+dylib and IPv4/IPv6 webhook binding.
- BlueBubbles "self-answering loop" risk requires a sent-GUID guard or `launchctl stop`.
- Apple Notes managed via `memo` CLI; Reminders via `remindctl` or `osascript`.
- Launchd management involves specific pitfalls: invisible emoji titles, symlink write failures, and SIGTERM issues with background terminals.
- Time Machine troubleshooting covers APFS purgeable-space discrepancies and SMB destination footprint checks.

## Concepts
- macOS automation
- BlueBubbles gateway
- Apple ecosystem integration
- launchd services
- iMessage automation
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
