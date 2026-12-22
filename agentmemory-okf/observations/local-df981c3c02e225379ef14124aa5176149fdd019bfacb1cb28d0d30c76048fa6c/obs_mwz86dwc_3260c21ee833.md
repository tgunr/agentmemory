---
type: FileRead
title: macos-integrations skill documentation viewed
description: skill_view returned Apple ecosystem integration details for Hermes Agent
resource: agentmemory://observation/obs_mwz86dwc_3260c21ee833
tags: ["macOS integrations", "iMessage", "BlueBubbles gateway", "launchd services", "Apple ecosystem automation", "fileread"]
timestamp: 2026-11-27T16:58:15.900839+00:00
source: agentmemory
session_id: local-df981c3c02e225379ef14124aa5176149fdd019bfacb1cb28d0d30c76048fa6c
importance: 3
confidence: 1
---
# Summary

The skill_view tool was invoked to read the macos-integrations skill documentation, which describes local macOS services and Apple ecosystem tools including iMessage via imsg, BlueBubbles gateway troubleshooting, Apple Notes/Reminders/FindMy access, Launchd service management, and menu bar apps with rumps. Two critical operational landmines are documented: a webhook IPv4/IPv6 bind trap and a Tahoe self-answering message loop requiring launchctl stop plus a sent-GUID guard.

## Facts
- Tool: skill_view with input {"name": "macos-integrations"}; status ok, duration 112 ms
- Skill: macos-integrations v1.0.0 by Hermes Agent, MIT license; covers iMessage/SMS, BlueBubbles gateway, Apple Notes, Reminders, FindMy, Launchd, Computer Use, menu bar apps
- iMessage via imsg CLI (brew install steipete/tap/imsg) + Full Disk Access; BlueBubbles on localhost:1234 with webhook on :8645
- Documented landmines: IPv4/IPv6 webhook bind trap (set BLUEBUBBLES_WEBHOOK_HOST to LAN IPv4) and Tahoe self-answering loop when helper_connected=false
- Health probe: scripts/bluebubbles-diag.sh; Reminders helper: scripts/reminders_osascript.py
- Reference files: imessage.md, bluebubbles-troubleshooting.md, bluebubbles-tahoe.md, bluebubbles-gateway.md, apple-notes.md, apple-reminders.md, findmy.md, macos-launchd.md, macos-menubar-apps.md

## Concepts
- macOS integrations
- iMessage
- BlueBubbles gateway
- launchd services
- Apple ecosystem automation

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
