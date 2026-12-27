---
type: Search
title: Viewed macos-integrations skill definition
description: skill_view for skill name "macos-integrations"
resource: agentmemory://observation/obs_mu5p2rae_00c3858deee8
tags: ["macOS integrations", "BlueBubbles gateway", "launchd services", "computer-use desktop automation", "rumps menu bar apps", "search"]
timestamp: 2026-09-17T15:38:50.149083+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 3
confidence: 1
---
# Summary

Retrieved the macos-integrations skill documentation, which catalogs local Apple/macOS integrations including messaging, notes, reminders, device tracking, launchd services, desktop automation, and menu bar apps. The skill references multiple markdown files and shell/python scripts, and documents critical operational pitfalls around BlueBubbles webhook binding and macOS Tahoe behavior.

## Facts
- Skill name: macos-integrations, version 1.0.0, author Hermes Agent, license MIT
- Tags: macOS, Apple, iMessage, Notes, Reminders, FindMy, launchd, automation
- Covers iMessage/SMS via imsg CLI, BlueBubbles gateway API, Apple Notes via memo CLI, Apple Reminders via remindctl/osascript, FindMy tracking
- Includes macOS launchd background services, computer-use desktop automation, and rumps menu bar apps with mode-based service manager
- Documented landmines: BlueBubbles IPv4/IPv6 webhook bind trap, Tahoe self-answering loop requiring launchctl stop + sent-GUID guard
- Health probe script: scripts/bluebubbles-diag.sh; Reminders helper: scripts/reminders_osascript.py

## Concepts
- macOS integrations
- BlueBubbles gateway
- launchd services
- computer-use desktop automation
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
