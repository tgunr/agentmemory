---
type: discovery
title: Viewed macos-integrations skill details
description: skill_view tool returned full skill metadata and content
resource: agentmemory://observation/obs_mu5uzcd1_5e3a410d9d9a
tags: ["macOS integrations", "iMessage/SMS", "BlueBubbles gateway", "macOS Launchd services", "computer use automation", "rumps menu bar apps", "discovery"]
timestamp: 2026-09-17T18:24:08.529601+00:00
source: agentmemory
session_id: 20260917_115919_b3b8b6
importance: 3
confidence: 1
---
# Summary

The agent retrieved the full macos-integrations skill definition, which catalogs local macOS and Apple ecosystem integrations including iMessage/SMS via imsg, BlueBubbles gateway troubleshooting, Apple Notes/Reminders, FindMy device tracking, Launchd background services, desktop computer-use automation, and rumps-based menu bar apps. This is a read-only discovery of existing capability documentation with no system changes made.

## Facts
- Skill name: macos-integrations, version 1.0.0, author Hermes Agent, license MIT
- Tags: macOS, Apple, iMessage, Notes, Reminders, FindMy, launchd, automation
- Sections: iMessage/SMS (imsg CLI), BlueBubbles Gateway, Apple Notes (memo CLI), Apple Reminders (remindctl/osascript), FindMy, macOS Launchd Services, Computer Use, macOS Menu Bar Apps (rumps)
- BlueBubbles server API runs on localhost:1234; webhook listens on :8645 via hermes gateway run
- Two documented landmines: IPv4/IPv6 webhook bind trap (set BLUEBUBBLES_WEBHOOK_HOST to LAN IPv4) and Tahoe self-answering loop when helper_connected=false
- Referenced files include references/imessage.md, references/bluebubbles-*.md, references/apple-notes.md, references/apple-reminders.md, references/findmy.md, references/macos-launchd.md, references/macos-menubar-apps.md
- Scripts: scripts/bluebubbles-diag.sh, scripts/reminders_osascript.py

## Concepts
- macOS integrations
- iMessage/SMS
- BlueBubbles gateway
- macOS Launchd services
- computer use automation
- rumps menu bar apps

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

_Importance: 3 · Confidence: 1_
