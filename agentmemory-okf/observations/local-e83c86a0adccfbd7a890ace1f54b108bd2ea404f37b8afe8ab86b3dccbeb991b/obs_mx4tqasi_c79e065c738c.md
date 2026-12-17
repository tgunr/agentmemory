---
type: discovery
title: Skill Discovery: macos-integrations
description: Overview of macOS and Apple ecosystem integration capabilities
resource: agentmemory://observation/obs_mx4tqasi_c79e065c738c
tags: ["macOS automation", "BlueBubbles gateway", "Launchd plists", "APFS purgeable space", "macOS Computer Use", "discovery"]
timestamp: 2026-12-01T15:00:27.810501+00:00
source: agentmemory
session_id: local-e83c86a0adccfbd7a890ace1f54b108bd2ea404f37b8afe8ab86b3dccbeb991b
importance: 7
confidence: 1
---
# Summary

The agent discovered the 'macos-integrations' skill documentation, which outlines various ways to interact with Apple services. It contains critical warnings regarding BlueBubbles networking, macOS Tahoe loops, and Launchd deployment pitfalls.

## Facts
- Supports iMessage/SMS via `imsg` CLI and BlueBubbles gateway (localhost:1234).
- BlueBubbles gateway requires `BLUEBUBBLES_WEBHOOK_HOST` set to LAN IPv4 to avoid IPv6 bind traps.
- BlueBubbles Tahoe users must address a self-answering loop via sent-GUID guards.
- Apple Notes managed via `memo` CLI; Reminders via `remindctl` or `osascript`.
- FindMy integration for device/AirTag tracking.
- Launchd management covers plist creation and debugging (e.g., exit code 78 for GUI apps).
- Time Machine troubleshooting addresses APFS purgeable-space discrepancies.
- macOS Computer Use allows background desktop driving (mouse/keyboard/screenshots).

## Concepts
- macOS automation
- BlueBubbles gateway
- Launchd plists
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

_Importance: 7 · Confidence: 1_
