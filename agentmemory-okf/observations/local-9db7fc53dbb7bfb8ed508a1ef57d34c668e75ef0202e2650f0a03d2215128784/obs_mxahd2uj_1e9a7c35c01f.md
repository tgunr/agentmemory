---
type: discovery
title: Skill Discovery: macos-integrations
description: Overview of macOS and Apple ecosystem integration capabilities
resource: agentmemory://observation/obs_mxahd2uj_1e9a7c35c01f
tags: ["macOS automation", "Apple ecosystem integrations", "BlueBubbles gateway", "Launchd services", "APFS purgeable space", "macOS computer use", "discovery"]
timestamp: 2026-12-05T14:00:52.651316+00:00
source: agentmemory
session_id: local-9db7fc53dbb7bfb8ed508a1ef57d34c668e75ef0202e2650f0a03d2215128784
importance: 5
confidence: 1
---
# Summary

The user retrieved the 'macos-integrations' skill documentation, which outlines how to interact with Apple services. This provides critical technical details on avoiding common pitfalls in iMessage automation, Launchd service management, and macOS system administration.

## Facts
- iMessage/SMS access via `imsg` CLI and BlueBubbles API (localhost:1234).
- BlueBubbles landmines: IPv4/IPv6 webhook binding trap and macOS Tahoe self-answering loops.
- Apple Notes managed via `memo` CLI; Reminders via `remindctl` or `osascript`.
- Launchd management includes pitfalls like emoji titles, volume symlink write failures, and SIGTERM issues with GUI apps.
- Time Machine troubleshooting covers APFS purgeable-space discrepancies and `tmutil` usage.
- Computer Use capability allows background macOS desktop control (mouse/keyboard) without stealing focus.

## Concepts
- macOS automation
- Apple ecosystem integrations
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
