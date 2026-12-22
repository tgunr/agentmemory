---
type: discovery
title: Viewed macos-integrations skill
description: skill_view retrieved Apple/macOS local integrations documentation
resource: agentmemory://observation/obs_mtk9xljw_9a27ad4b450b
tags: ["macOS integrations", "iMessage SMS", "BlueBubbles gateway", "launchd services", "rumps menu bar apps", "computer-use automation", "discovery"]
timestamp: 2026-09-02T15:51:45.497364+00:00
source: agentmemory
session_id: 20260902_100255_142a07
importance: 4
confidence: 1
---
# Summary

Viewed the macos-integrations skill which documents Apple/macOS local integrations including iMessage/SMS, Notes, Reminders, FindMy, launchd background services, computer-use desktop automation, and rumps-based menu bar apps. The skill covers CLI tools (imsg, memo, remindctl), BlueBubbles gateway wiring into Hermes prompts, and documented pitfalls such as the Tahoe SIP+dylib fix and self-answering loop emergency stop.

## Facts
- Skill name: macos-integrations, version 1.0.0, author: Hermes Agent, license: MIT
- Tags: macOS, Apple, iMessage, Notes, Reminders, FindMy, launchd, automation
- Integrations documented: iMessage/SMS via imsg CLI, BlueBubbles gateway API (localhost:1234), Apple Notes via memo CLI, Reminders via remindctl/osascript, FindMy device tracking, macOS Launchd services, computer-use desktop automation, menu bar apps via rumps
- BlueBubbles landmines: IPv4/IPv6 webhook bind trap and Tahoe self-answering loop when helper_connected=false
- Health probe script: scripts/bluebubbles-diag.sh; Reminders helper: scripts/reminders_osascript.py

## Concepts
- macOS integrations
- iMessage SMS
- BlueBubbles gateway
- launchd services
- rumps menu bar apps
- computer-use automation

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

_Importance: 4 · Confidence: 1_
