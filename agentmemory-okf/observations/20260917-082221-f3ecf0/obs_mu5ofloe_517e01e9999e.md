---
type: discovery
title: macOS integrations skill documented
description: skill_view returned macos-integrations v1.0.0 documentation
resource: agentmemory://observation/obs_mu5ofloe_517e01e9999e
tags: ["macOS integrations", "BlueBubbles gateway", "launchd background services", "Apple ecosystem automation", "integrations macOS", "discovery"]
timestamp: 2026-09-17T15:20:49.787937+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 5
confidence: 1
---
# Summary

Viewed the macos-integrations skill which documents local macOS and Apple ecosystem integrations including messaging, notes, reminders, device tracking, launchd services, desktop automation, and menu bar apps. The skill includes detailed troubleshooting for BlueBubbles gateway and launchd configuration pitfalls. This matters as a reference for macOS-specific automation capabilities within the Hermes agent ecosystem.

## Facts
- Skill name: macos-integrations, version 1.0.0, author: Hermes Agent, license: MIT
- Covers iMessage/SMS via imsg CLI, Apple Notes via memo CLI, Reminders via remindctl/osascript, FindMy device tracking, macOS launchd background services, computer-use desktop automation, and menu bar apps with rumps
- BlueBubbles gateway docs cover webhook bind trap (BLUEBUBBLES_WEBHOOK_HOST to LAN IPv4) and Tahoe self-answering loop (emergency launchctl stop + sent-GUID guard)
- Launchd pitfalls: emoji menu bar titles may render invisible, write_file fails through volume symlinks, terminal(background=true) SIGTERMs GUI apps, launchctl bootstrap exit 78 needs proper domain
- Referenced files include references/imessage.md, references/bluebubbles-*.md, references/apple-notes.md, references/apple-reminders.md, references/findmy.md, references/macos-launchd.md, references/macos-menubar-apps.md, scripts/bluebubbles-diag.sh, scripts/reminders_osascript.py

## Concepts
- macOS integrations
- BlueBubbles gateway
- launchd background services
- Apple ecosystem automation
- integrations macOS

## Files
- `references/imessage.md`
- `references/bluebubbles-troubleshooting.md`
- `references/bluebubbles-tahoe.md`
- `references/bluebubbles-gateway.md`
- `references/apple-notes.md`
- `references/apple-reminders.md`
- `references/findmy.md`
- `references/macos-launchd.md`
- `references/macos-menubar-apps.md`
- `scripts/bluebubbles-diag.sh`
- `scripts/reminders_osascript.py`

_Importance: 5 · Confidence: 1_
