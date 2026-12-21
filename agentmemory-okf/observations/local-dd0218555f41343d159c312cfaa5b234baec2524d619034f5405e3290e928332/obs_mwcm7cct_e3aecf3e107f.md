---
type: discovery
title: Viewed macos-integrations skill documentation
description: Skill view for Apple/macOS local integrations (iMessage, Notes, Reminders, FindMy, launchd, computer-use)
resource: agentmemory://observation/obs_mwcm7cct_e3aecf3e107f
tags: ["macOS integrations", "iMessage / BlueBubbles gateway", "launchd services", "AppleScript automation", "rumps menu bar apps", "macOSコンピュータ操作", "discovery"]
timestamp: 2026-11-11T21:12:13.131708+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 4
confidence: 1
---
# Summary

Retrieved the full macos-integrations skill document, which catalogs local macOS/Apple ecosystem integrations including iMessage/SMS, BlueBubbles gateway, Notes, Reminders, FindMy, launchd background services, computer-use desktop automation, and menu bar apps. The document includes concrete CLI tools, configuration pitfalls, and referenced script files. This matters as a reference for macOS automation and local Apple service integration within Hermes.

## Facts
- Skill name: macos-integrations, version 1.0.0, author Hermes Agent, license MIT
- Tags: macOS, Apple, iMessage, Notes, Reminders, FindMy, launchd, automation
- iMessage/SMS via imsg CLI (brew install steipete/tap/imsg, Full Disk Access); BlueBubbles gateway on localhost:1234 with webhook on :8645
- BlueBubbles landmines: IPv4/IPv6 webhook bind trap (set BLUEBUBBLES_WEBHOOK_HOST to LAN IPv4) and Tahoe self-answering loop (helper_connected=false causes infinite self-replies)
- Apple Notes via memo CLI; Apple Reminders via remindctl or osascript (scripts/reminders_osascript.py)
- FindMy device/AirTag tracking via FindMy.app on macOS
- Launchd services: plist management, emoji menu bar titles may render invisible, write_file fails via volume symlinks, terminal(background=true) SIGTERMs GUI apps, launchctl bootstrap exit 78 needs proper domain
- Computer use and rumps-based menu bar apps with YAML-defined work modes also covered

## Concepts
- macOS integrations
- iMessage / BlueBubbles gateway
- launchd services
- AppleScript automation
- rumps menu bar apps
- macOSコンピュータ操作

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
