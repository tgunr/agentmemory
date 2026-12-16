---
type: discovery
title: Skill Discovery: macos-integrations
description: Overview of macOS and Apple ecosystem automation capabilities
resource: agentmemory://observation/obs_mx7olz0w_41a6914a68c9
tags: ["macOS automation", "BlueBubbles API", "launchd", "Apple Notes API", "APFS purgeable space", "Computer Use", "discovery"]
timestamp: 2026-12-03T15:00:26.384681+00:00
source: agentmemory
session_id: local-87f59f13438368ff154eec7f64111c842eb1eeaf7b856099fa20df1727cf2e02
importance: 6
confidence: 1
---
# Summary

The agent retrieved the 'macos-integrations' skill documentation, which serves as a comprehensive guide for interacting with the Apple ecosystem. It contains critical troubleshooting information for BlueBubbles, Launchd, and Time Machine, as well as instructions for background computer use.

## Facts
- Provides access to iMessage/SMS via `imsg` CLI and BlueBubbles server API.
- Includes BlueBubbles troubleshooting: auth issues (check `config.db`), IPv4/IPv6 webhook binding traps, and the macOS Tahoe self-answering loop.
- Apple Notes management via `memo` CLI and Reminders via `remindctl` or `osascript`.
- FindMy integration for device/AirTag tracking.
- Launchd service management with specific pitfalls: emoji menu bar titles, volume symlink `write_file` failures, and `launchctl bootstrap` exit 78.
- Time Machine diagnostics focusing on APFS purgeable-space discrepancies and `tmutil` usage.
- macOS Computer Use: background desktop driving (mouse/keyboard) without stealing user focus.

## Concepts
- macOS automation
- BlueBubbles API
- launchd
- Apple Notes API
- APFS purgeable space
- Computer Use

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

_Importance: 6 · Confidence: 1_
