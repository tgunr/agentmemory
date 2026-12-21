---
type: subagent
title: macos-integrations skill documentation viewed
description: skill_view returned v1.0.0 by Hermes Agent covering Apple ecosystem tools
resource: agentmemory://observation/obs_mx3eafhs_d161dd5aa951
tags: ["macOS integrations", "Apple ecosystem", "iMessage", "BlueBubbles", "launchd", "Time Machine", "Apple Notes", "Apple Reminders", "subagent"]
timestamp: 2026-11-30T15:00:26.992560+00:00
source: agentmemory
session_id: local-a204863e4102f73f25bbfdeed3a73e667a3cee37c2e83ac80758e29be0bcb067
importance: 3
confidence: 1
---
# Summary

The skill_view tool returned the macos-integrations skill documentation (v1.0.0 by Hermes Agent), which catalogs local macOS services and Apple ecosystem integrations. Key areas include iMessage via imsg CLI, BlueBubbles gateway with two documented landmines (IPv4/IPv6 webhook bind trap and Tahoe self-answering loop), Apple Notes via memo CLI, Reminders via remindctl/osascript, FindMy device tracking, Launchd background services, Time Machine backup diagnosis, and macOS Computer Use. This is a read-only observation of reference documentation with no system changes.

## Facts
- Tool: skill_view, skill name: macos-integrations, version: 1.0.0, author: Hermes Agent, license: MIT
- Tags: macOS, Apple, iMessage, Notes, Reminders, FindMy, launchd, automation
- Sections documented: iMessage/SMS (imsg CLI), BlueBubbles Gateway (localhost:1234, webhook :8645), Apple Notes (memo CLI), Apple Reminders (remindctl/osascript), FindMy, macOS Launchd Services, Time Machine Backups, Computer Use
- BlueBubbles landmines: IPv4/IPv6 webhook bind trap (set BLUEBUBBLES_WEBHOOK_HOST to LAN IPv4) and Tahoe self-answering loop when helper_connected=false
- Reference files: references/imessage.md, references/bluebubbles-troubleshooting.md, references/bluebubbles-tahoe.md, references/bluebubbles-gateway.md, references/apple-notes.md, references/apple-reminders.md, references/findmy.md, references/macos-launchd.md, references/time-machine.md
- Scripts: scripts/bluebubbles-diag.sh, scripts/reminders_osascript.py
- Task ID: cron:d83aeb5238b5:c8cd75c9d4f94fc9a319fed0e2b47fa3, duration: 401ms, status: ok

## Concepts
- macOS integrations
- Apple ecosystem
- iMessage
- BlueBubbles
- launchd
- Time Machine
- Apple Notes
- Apple Reminders
- FindMy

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

_Importance: 3 · Confidence: 1_
