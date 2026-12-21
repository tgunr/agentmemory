---
type: FileRead
title: Loaded macos-integrations skill reference
description: Skill view succeeded for Apple/macOS integration guidance
resource: agentmemory://observation/obs_mxeropww_b0c7be09e2f5
tags: ["macOS integrations", "Apple ecosystem", "iMessage", "BlueBubbles gateway", "Apple Notes", "Apple Reminders", "FindMy", "launchd LaunchAgent", "fileread"]
timestamp: 2026-12-08T14:00:56.624588+00:00
source: agentmemory
session_id: local-bb8f3197a4613591e7fcf7216586d0dbca94cf26dce34174ca99f566ede2ad9a
importance: 3
confidence: 1
---
# Summary

Retrieved the macos-integrations skill document, which catalogs local macOS services and Apple ecosystem tooling: iMessage/SMS via imsg, BlueBubbles gateway troubleshooting (including IPv6 webhook bind trap and Tahoe self-answering loop), Apple Notes via memo, Reminders via remindctl/osascript, FindMy, launchd services, and Time Machine repair. This reference provides the operational knowledge needed for Apple-app automation tasks on macOS.

## Facts
- Skill name: macos-integrations, version 1.0.0, author Hermes Agent, license MIT
- Description: Apple app data & integrations: Books, Notes, Messages
- Tags: macOS, Apple, iMessage, Notes, Reminders, FindMy, launchd, automation
- iMessage/SMS via `imsg` CLI (brew install steipete/tap/imsg, requires Full Disk Access) in references/imessage.md
- BlueBubbles gateway on localhost:1234; webhook on :8645; auth vars BLUEBUBBLES_ALLOW_*, BLUEBUBBLES_WEBHOOK_HOST; authoritative config is server config.db not .env
- Documented landmines: IPv4/IPv6 webhook bind trap (inbound silently dead, set BLUEBUBBLES_WEBHOOK_HOST to LAN IPv4) and Tahoe self-answering loop when helper_connected=false (emergency launchctl stop + sent-GUID guard)
- Re-runnable health probe: scripts/bluebubbles-diag.sh
- Apple Notes via `memo` CLI; Apple Reminders via `remindctl` or osascript (helper scripts/reminders_osascript.py); FindMy location queries; Time Machine fixes (APFS purgeable-space discrepancy, tmutil delete)
- macOS launchd learnings: emoji menu bar titles may render invisible, write_file fails through volume symlinks (use terminal/heredoc), terminal(background=true) SIGTERMs GUI apps (use LaunchAgent), launchctl bootstrap exit 78 on GUI apps requires proper domain + logging
- Computer Use capability documented separately in macos-computer-use skill

## Concepts
- macOS integrations
- Apple ecosystem
- iMessage
- BlueBubbles gateway
- Apple Notes
- Apple Reminders
- FindMy
- launchd LaunchAgent
- Time Machine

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
