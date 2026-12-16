---
type: discovery
title: Skill Discovery: macos-integrations
description: Overview of macOS and Apple ecosystem integration capabilities
resource: agentmemory://observation/obs_mx7mgvb2_db5e39d74bbb
tags: ["macOS automation", "Apple ecosystem integration", "BlueBubbles gateway", "Launchd plist management", "Apple Notes API", "macOS Computer Use", "APFS purgeable space", "discovery"]
timestamp: 2026-12-03T14:00:29.054449+00:00
source: agentmemory
session_id: local-53ce79f95b29f79447318570549993ded8bd87b9bb703b69a69569386b322c40
importance: 7
confidence: 1
---
# Summary

The agent discovered the 'macos-integrations' skill set, which provides deep integration with Apple services. This includes critical troubleshooting knowledge for BlueBubbles, Launchd service management, and automated macOS desktop control.

## Facts
- Integrations include iMessage (imsg CLI), BlueBubbles gateway, Apple Notes (memo CLI), Apple Reminders (remindctl/osascript), FindMy, and Launchd.
- BlueBubbles gateway requires specific environment variables (BLUEBUBBLES_ALLOW_*) and has known IPv4/IPv6 webhook bind issues.
- BlueBubbles Tahoe integration requires a SIP+dylib fix and a sent-GUID guard to prevent self-answering loops.
- Launchd management includes caveats regarding emoji titles, volume symlinks, and SIGTERMs on GUI apps.
- Time Machine troubleshooting covers APFS purgeable-space discrepancies and manual thinning via tmutil.
- macOS Computer Use allows background desktop driving (mouse/keyboard/screenshots) without stealing user focus.

## Concepts
- macOS automation
- Apple ecosystem integration
- BlueBubbles gateway
- Launchd plist management
- Apple Notes API
- macOS Computer Use
- APFS purgeable space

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

_Importance: 7 · Confidence: 1_
