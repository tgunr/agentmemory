---
type: discovery
title: Loaded macos-integrations skill reference for Apple app automation
description: Skill view returned v1.0.0 macOS integration docs covering iMessage, BlueBubbles, Notes, Reminders, FindMy, launchd, Time Machine, and computer use
resource: agentmemory://observation/obs_mwzeynvq_2bb2f8b62466
tags: ["macOS Apple integrations", "iMessage CLI imsg", "BlueBubbles gateway API", "launchd plists", "Apple Notes memo CLI", "Apple Reminders osascript", "FindMy device tracking", "Time Machine APFS purgeable space", "discovery"]
timestamp: 2026-11-27T20:08:12.902876+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 2
confidence: 1
---
# Summary

The agent loaded the macos-integrations skill to discover how to automate Apple ecosystem apps on macOS. The skill provided reference documentation for iMessage/BlueBubbles, Notes, Reminders, FindMy, launchd services, and Time Machine, including known pitfalls such as the webhook IPv4 bind trap and the Tahoe self-answering loop. This knowledge is reusable for future macOS automation and integration tasks.

## Facts
- Skill macos-integrations version 1.0.0, author Hermes Agent, license MIT, tagged macOS/Apple/iMessage/Notes/Reminders/FindMy/launchd/automation.
- iMessage and SMS via imsg CLI installed with brew install steipete/tap/imsg plus Full Disk Access; supports reading history, sending, attachments, and BlueBubbles gateway troubleshooting.
- BlueBubbles gateway uses server API on localhost:1234; authoritative auth source is the server config.db, not .env; webhook runs on port 8645 via hermes gateway run with hermes pairing approve bluebubbles and BLUEBUBBLES_ALLOW_* auth vars.
- BlueBubbles landmines: IPv4/IPv6 webhook bind trap where inbound silently dies unless BLUEBUBBLES_WEBHOOK_HOST is set to LAN IPv4; macOS Tahoe self-answering loop when helper_connected=false causing Hermes to reply to itself forever, mitigated by emergency launchctl stop and a code-level sent-GUID guard; health probe script scripts/bluebubbles-diag.sh.
- Apple Notes managed via memo CLI (create, search, edit); Apple Reminders via remindctl for interactive Terminal use or osascript for automation/cron (TCC-robust, with verified pitfalls), helper script scripts/reminders_osascript.py.
- FindMy tracks Apple devices and AirTags on macOS via FindMy.app location queries.
- macOS launchd docs cover plist creation, environment variables, logging, and pitfalls: emoji menu bar titles may render invisible so test with ASCII first; write_file fails through volume symlinks so use terminal/heredoc; terminal background mode SIGTERMs GUI apps so use LaunchAgent; launchctl bootstrap exit 78 on GUI apps needs proper domain and logging.
- Time Machine troubleshooting covers disk full failures where auto-thinning fails, APFS purgeable-space discrepancy (container free space differs from Time Machine actual free space), tmutil delete syntax, manual thinning, and triggering backups after cleanup.
- Background desktop control (screenshots, mouse, keyboard, scroll, drag) without stealing user focus is documented in the macos-computer-use skill; menu bar apps section was truncated in the returned content.

## Concepts
- macOS Apple integrations
- iMessage CLI imsg
- BlueBubbles gateway API
- launchd plists
- Apple Notes memo CLI
- Apple Reminders osascript
- FindMy device tracking
- Time Machine APFS purgeable space
- TCC permissions
- macOS Tahoe SIP
- webhook IPv4/IPv6 binding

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

_Importance: 2 · Confidence: 1_
