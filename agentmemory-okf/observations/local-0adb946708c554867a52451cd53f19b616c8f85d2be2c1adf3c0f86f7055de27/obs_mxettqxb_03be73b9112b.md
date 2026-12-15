---
type: discovery
title: Skill Discovery: macos-integrations
description: Detailed overview of macOS and Apple ecosystem integration capabilities
resource: agentmemory://observation/obs_mxettqxb_03be73b9112b
tags: ["macOS automation", "BlueBubbles gateway", "Apple ecosystem integration", "launchd service management", "APFS purgeable space", "TCC (Transparency, Consent, and Control)", "discovery"]
timestamp: 2026-12-08T15:00:50.447065+00:00
source: agentmemory
session_id: local-0adb946708c554867a52451cd53f19b616c8f85d2be2c1adf3c0f86f7055de27
importance: 7
confidence: 1
---
# Summary

The agent retrieved the 'macos-integrations' skill documentation, which outlines extensive capabilities for interacting with the Apple ecosystem. It highlights several critical technical 'landmines' regarding BlueBubbles networking and macOS Tahoe automation loops that must be avoided.

## Facts
- iMessage/SMS accessible via `imsg` CLI (requires Full Disk Access).
- BlueBubbles Gateway integration supports programmatic iMessage access via API (localhost:1234).
- BlueBubbles critical pitfall: IPv4/IPv6 webhook bind trap; requires `BLUEBUBBLES_WEBHOOK_HOST` set to LAN IPv4.
- BlueBubbles critical pitfall: macOS Tahoe self-answering loop when `helper_connected=false` requires sent-GUID guards.
- Apple Notes managed via `memo` CLI; Apple Reminders via `remindctl` or `osascript` (TCC-robust).
- Launchd services management includes plist creation and troubleshooting common pitfalls like invisible emoji titles or symlink write failures.
- Time Machine diagnostics cover APFS purgeable-space discrepancies and manual thinning via `tmutil`.
- macOS Computer Use allows background desktop driving (mouse/keyboard) without stealing user focus.

## Concepts
- macOS automation
- BlueBubbles gateway
- Apple ecosystem integration
- launchd service management
- APFS purgeable space
- TCC (Transparency, Consent, and Control)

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
