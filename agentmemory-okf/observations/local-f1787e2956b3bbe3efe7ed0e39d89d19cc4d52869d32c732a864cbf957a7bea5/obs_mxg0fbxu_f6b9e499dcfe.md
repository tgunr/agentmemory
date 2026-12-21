---
type: discovery
title: Loaded macos-integrations skill: Apple app automation
description: Skill v1.0.0 documenting iMessage, Notes, Reminders, FindMy, launchd, and Time Machine on macOS
resource: agentmemory://observation/obs_mxg0fbxu_f6b9e499dcfe
tags: ["macOS integrations", "iMessage automation", "BlueBubbles gateway", "launchd", "Apple Notes", "Apple Reminders", "FindMy", "Time Machine", "discovery"]
timestamp: 2026-12-09T10:53:21.330481+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 5
confidence: 1
---
# Summary

The agent loaded the macos-integrations skill, which catalogs local macOS Apple integrations and their CLI/automation paths. The documentation contains critical troubleshooting landmines (webhook host binding and the Tahoe self-answering loop) and practical launchd pitfalls. It matters because it provides reusable procedures and scripts for automating Apple apps on macOS.

## Facts
- Skill "macos-integrations" v1.0.0 by Hermes Agent (MIT), tagged macOS, Apple, iMessage, Notes, Reminders, FindMy, launchd, automation.
- iMessage/SMS handled via the `imsg` CLI (brew install steipete/tap/imsg plus Full Disk Access) and/or BlueBubbles server API on localhost:1234.
- Two documented BlueBubbles landmines: IPv4/IPv6 webhook bind trap (inbound silently dead unless BLUEBUBBLES_WEBHOOK_HOST is set to LAN IPv4) and the macOS Tahoe self-answering loop when helper_connected=false (emergency launchctl stop plus a code-level sent-GUID guard).
- Gateway wiring uses `hermes gateway run`, `hermes pairing approve bluebubbles`, BLUEBUBBLES_ALLOW_* auth vars, and a webhook on :8645; re-runnable health probe at scripts/bluebubbles-diag.sh.
- Apple Notes via the `memo` CLI; Apple Reminders via `remindctl` or osascript (TCC-robust, per VERIFIED pitfalls), with reusable helper scripts/reminders_osascript.py.
- FindMy tracks Apple devices and AirTags; Time Machine docs cover "disk full" failures, the APFS purgeable-space discrepancy (container free != TM actual free), `tmutil delete` syntax, manual thinning, and post-cleanup backup triggering.
- Recent launchd learnings: emoji menu bar titles may render invisible (test ASCII first), `write_file` fails through volume symlinks (use terminal/heredoc), `terminal(background=true)` SIGTERMs GUI apps (use LaunchAgent), and `launchctl bootstrap` exit 78 on GUI apps needs the proper domain plus logging.

## Concepts
- macOS integrations
- iMessage automation
- BlueBubbles gateway
- launchd
- Apple Notes
- Apple Reminders
- FindMy
- Time Machine
- TCC permissions

## Files
- `references/imessage.md`
- `references/bluebubbles-gateway.md`
- `references/bluebubbles-troubleshooting.md`
- `references/bluebubbles-tahoe.md`
- `references/apple-notes.md`
- `references/apple-reminders.md`
- `references/findmy.md`
- `references/macos-launchd.md`
- `references/time-machine.md`
- `scripts/bluebubbles-diag.sh`
- `scripts/reminders_osascript.py`

_Importance: 5 · Confidence: 1_
