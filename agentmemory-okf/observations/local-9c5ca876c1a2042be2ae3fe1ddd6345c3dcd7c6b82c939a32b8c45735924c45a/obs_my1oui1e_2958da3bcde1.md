---
type: FileRead
title: View macos-integrations skill content
description: Retrieved skill documentation for macOS/Apple integrations
resource: agentmemory://observation/obs_my1oui1e_2958da3bcde1
tags: ["macOS integrations", "BlueBubbles gateway", "iMessage automation", "launchd services", "Time Machine diagnostics", "Apple Reminders osascript", "fileread"]
timestamp: 2026-12-24T15:00:09.554404+00:00
source: agentmemory
session_id: local-9c5ca876c1a2042be2ae3fe1ddd6345c3dcd7c6b82c939a32b8c45735924c45a
importance: 3
confidence: 1
---
# Summary

The skill_view call successfully returned the full macos-integrations skill documentation, covering Apple ecosystem integrations from iMessage and BlueBubbles to Notes, Reminders, FindMy, Launchd services, and Time Machine. Notable documented pitfalls include BlueBubbles webhook IPv4/IPv6 binding and self-answering loops, Launchd GUI-app handling, and Time Machine APFS purgeable-space issues. The output was truncated during the Time Machine section.

## Facts
- skill_view returned success for name "macos-integrations" (v1.0.0, author Hermes Agent, MIT)
- Description: Apple app data & integrations: Books, Notes, Messages.
- Tags: macOS, Apple, iMessage, Notes, Reminders, FindMy, launchd, automation
- Sections documented: iMessage/SMS, BlueBubbles Gateway, Apple Notes, Apple Reminders, FindMy, macOS Launchd Services, Time Machine Backups (truncated)
- iMessage/SMS uses imsg CLI (brew install steipete/tap/imsg) + Full Disk Access; references/imessage.md
- BlueBubbles Gateway: auth/password-mismatch diagnosis via config.db (not .env), helper_connected checks, send patterns; references bluebubbles-troubleshooting.md, bluebubbles-tahoe.md, bluebubbles-gateway.md
- BlueBubbles landmine 1: IPv4/IPv6 webhook bind trap — set BLUEBUBBLES_WEBHOOK_HOST to LAN IPv4 or inbound silently dead
- BlueBubbles landmine 2: Tahoe self-answering loop when helper_connected=false — emergency launchctl stop + sent-GUID guard
- Health probe script: scripts/bluebubbles-diag.sh
- Apple Notes via memo CLI (references/apple-notes.md); Apple Reminders via remindctl or osascript with TCC-robust pitfalls (references/apple-reminders.md)
- Reusable helper script: scripts/reminders_osascript.py
- Launchd recent learnings: emoji menu bar titles may render invisible; write_file fails through volume symlinks; terminal(background=true) SIGTERMs GUI apps; launchctl bootstrap exit 78 needs proper domain + logging
- Time Machine section truncated mid-content (APFS purgeable-space discrepancy, tmutil delete syntax, manual thinning, SMB destination checks)

## Concepts
- macOS integrations
- BlueBubbles gateway
- iMessage automation
- launchd services
- Time Machine diagnostics
- Apple Reminders osascript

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
