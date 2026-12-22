---
type: discovery
title: Loaded macos-integrations skill for Apple/macOS tooling
description: Skill metadata and reference details for iMessage, Notes, Reminders, FindMy, launchd, computer use, and menu bar apps
resource: agentmemory://observation/obs_mwclwt3h_6c0dc8c89ef1
tags: ["macOS integrations", "iMessage CLI imsg", "BlueBubbles gateway", "Hermes gateway pairing", "Apple Notes memo CLI", "Apple Reminders osascript", "FindMy device tracking", "launchd LaunchAgent", "discovery"]
timestamp: 2026-11-11T21:04:01.611692+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 4
confidence: 1
---
# Summary

The agent loaded the macos-integrations skill to understand available local Apple/macOS capabilities. The skill documents multiple integrations and several operational pitfalls, especially BlueBubbles webhook/self-repair issues and launchd/computer-use behavior.

## Facts
- macos-integrations skill version 1.0.0 by Hermes Agent, MIT license, covers local macOS/Apple integrations plus macos-launchd and computer-use.
- iMessage/SMS integration uses the imsg CLI via brew install steipete/tap/imsg and requires Full Disk Access; supports reading conversation history, sending messages, and managing attachments.
- BlueBubbles provides programmatic iMessage access via a localhost:1234 server API; troubleshooting notes that authoritative auth/password-mismatch diagnosis is the server config.db, not .env, and includes helper_connected checks and send patterns.
- BlueBubbles gateway can feed iMessages into Hermes as prompts using hermes gateway run, hermes pairing approve bluebubbles, and BLUEBUBBLES_ALLOW_* auth vars with a webhook on :8645.
- Two documented BlueBubbles landmines: IPv4/IPv6 webhook bind trap where inbound silently dies unless BLUEBUBBLES_WEBHOOK_HOST is set to LAN IPv4; and Tahoe self-answering loop when helper_connected=false causes Hermes to reply to itself forever, requiring emergency launchctl stop and a code-level sent-GUID guard.
- references/bluebubbles-tahoe.md covers a macOS Tahoe SIP+dylib fix; reusable BlueBubbles health probe is scripts/bluebubbles-diag.sh.
- Apple Notes are managed with the memo CLI for create, search, and edit operations.
- Apple Reminders use remindctl for interactive Terminal use or osascript for automation/cron because it is TCC-robust; reusable helper is scripts/reminders_osascript.py, with verified pitfalls in the reference.
- FindMy tracks Apple devices and AirTags via FindMy.app on macOS, including location queries for device tracking.
- macOS launchd guidance covers plist creation, environment variables, logging, and pitfalls; recent learnings include emoji menu bar titles may be invisible so test ASCII first, write_file fails through volume symlinks so use terminal/heredoc, terminal background=true can SIGTERM GUI apps so use LaunchAgent, and launchctl bootstrap exit 78 on GUI apps needs proper domain and logging.
- Computer use drives the macOS desktop in the background with screenshots, mouse, keyboard, scroll, and drag without stealing user cursor or keyboard focus; documented in the macos-computer-use skill.
- macOS menu bar apps use the rumps Python library and a mode-based service manager pattern with YAML-defined modes such as AI, Dev, Design, Comms, and Minimal that declare required launch agents/apps; rumps pitfalls include rumps.separator not being MenuItem.set_separator(), and setup uses uv venv, LaunchAgent packaging, and an existing mode-switch implementation with details truncated in the observation.

## Concepts
- macOS integrations
- iMessage CLI imsg
- BlueBubbles gateway
- Hermes gateway pairing
- Apple Notes memo CLI
- Apple Reminders osascript
- FindMy device tracking
- launchd LaunchAgent
- macOS computer use
- rumps menu bar apps
- mode-based service manager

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
