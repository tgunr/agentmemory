---
type: discovery
title: Skill View: macos-integrations
description: Overview of macOS and Apple ecosystem integration capabilities
resource: agentmemory://observation/obs_mxj20ci7_12aecb5c08f0
tags: ["macOS automation", "BlueBubbles gateway", "iMessage CLI", "launchd services", "Time Machine troubleshooting", "APFS purgeable space", "discovery"]
timestamp: 2026-12-11T14:00:59.983974+00:00
source: agentmemory
session_id: local-d133cf5420c159cb6c072ad6330a02f54fd44e723c53c6df15d6a3a58c42d56d
importance: 5
confidence: 1
---
# Summary

The agent retrieved the 'macos-integrations' skill definition, which outlines various methods for interacting with the Apple ecosystem. This includes specific CLI tools, troubleshooting guides for BlueBubbles, and critical warnings regarding automation loops and network binding.

## Facts
- iMessage/SMS managed via `imsg` CLI (requires Full Disk Access).
- BlueBubbles gateway provides programmatic iMessage access via API at localhost:1234.
- BlueBubbles "landmines": IPv4/IPv6 webhook bind trap and the macOS Tahoe self-answering loop.
- Apple Notes managed via `memo` CLI; Apple Reminders via `remindctl` or `osascript`.
- FindMy integration allows location queries for Apple devices/AirTags.
- Launchd services management involves plist creation and troubleshooting exit code 78.
- Time Machine diagnostics cover APFS purgeable-space discrepancies and SMB destination issues.

## Concepts
- macOS automation
- BlueBubbles gateway
- iMessage CLI
- launchd services
- Time Machine troubleshooting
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
