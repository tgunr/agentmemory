---
type: CommandRun
title: Viewed macos-integrations skill documentation
description: skill_view returned full skill content for Apple ecosystem integrations
resource: agentmemory://observation/obs_mwzfehs0_ad35def862c4
tags: ["macOS integrations", "BlueBubbles gateway", "iMessage automation", "launchd services", "Hermes agent skill", "commandrun"]
timestamp: 2026-11-27T20:20:31.488986+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 4
confidence: 1
---
# Summary

The agent invoked skill_view to retrieve the macos-integrations skill, which documents local macOS services and Apple ecosystem tooling. The response included detailed integration guides for iMessage, BlueBubbles gateway, Apple Notes, Reminders, FindMy, launchd, and Time Machine, along with specific pitfalls and operational scripts. This matters because it surfaces architectural traps (webhook binding, self-answering message loops) and reusable helper scripts relevant to Hermes macOS automation.

## Facts
- Tool: skill_view with input name=macos-integrations
- Skill version: 1.0.0, author: Hermes Agent, license: MIT
- Tags: macOS, Apple, iMessage, Notes, Reminders, FindMy, launchd, automation
- Sections include: iMessage/SMS via imsg CLI, BlueBubbles Gateway, Apple Notes via memo CLI, Apple Reminders via remindctl/osascript, FindMy, Launchd Services, Time Machine Backups, Computer Use, Menu Bar Apps
- Documented BlueBubbles landmines: IPv4/IPv6 webhook bind trap (set BLUEBUBBLES_WEBHOOK_HOST to LAN IPv4) and Tahoe self-answering loop (emergency launchctl stop + sent-GUID guard)
- Health probe script: scripts/bluebubbles-diag.sh
- Reminders helper: scripts/reminders_osascript.py
- Tool call succeeded in 63ms, no error

## Concepts
- macOS integrations
- BlueBubbles gateway
- iMessage automation
- launchd services
- Hermes agent skill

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

_Importance: 4 · Confidence: 1_
