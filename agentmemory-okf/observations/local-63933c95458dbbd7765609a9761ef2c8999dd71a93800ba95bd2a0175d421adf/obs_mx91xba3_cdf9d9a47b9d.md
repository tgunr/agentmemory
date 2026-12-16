---
type: discovery
title: Skill Discovery: macos-integrations
description: Overview of macOS and Apple ecosystem integration capabilities
resource: agentmemory://observation/obs_mx91xba3_cdf9d9a47b9d
tags: ["macOS automation", "BlueBubbles gateway", "Apple ecosystem integrations", "Launchd services", "APFS purgeable space", "macOS Computer Use", "discovery"]
timestamp: 2026-12-04T14:00:56.667021+00:00
source: agentmemory
session_id: local-63933c95458dbbd7765609a9761ef2c8999dd71a93800ba95bd2a0175d421adf
importance: 5
confidence: 1
---
# Summary

The agent retrieved the documentation for the 'macos-integrations' skill. This provides a comprehensive map of available tools for interacting with Apple services like iMessage, Notes, Reminders, and macOS system services like Launchd and Time Machine.

## Facts
- Includes iMessage/SMS via `imsg` CLI and BlueBubbles gateway API.
- BlueBubbles gateway troubleshooting involves `config.db` rather than `.env` for auth.
- Critical BlueBubbles landmine: IPv4/IPv6 webhook bind trap (set `BLUEBUBBLES_WEBHOOK_HOST` to LAN IPv4).
- Critical BlueBubbles landmine: macOS Tahoe self-answering loop when `helper_connected=false`.
- Apple Notes managed via `memo` CLI; Reminders via `remindctl` or `osascript`.
- Launchd services: `write_file` fails through volume symlinks; use terminal/heredoc.
- Time Machine: APFS purgeable-space discrepancy affects backup diagnosis.
- macOS Computer Use: background desktop driving (mouse/keyboard/screenshot) without stealing focus.

## Concepts
- macOS automation
- BlueBubbles gateway
- Apple ecosystem integrations
- Launchd services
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

_Importance: 5 · Confidence: 1_
