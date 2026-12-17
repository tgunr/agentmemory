---
type: discovery
title: macOS Integrations Skill Overview
description: Discovery of available macOS and Apple ecosystem integration capabilities
resource: agentmemory://observation/obs_mx4rl9zk_5bd3db944e67
tags: ["macOS automation", "BlueBubbles gateway", "launchd plists", "iMessage CLI", "APFS purgeable space", "macOS computer use", "discovery"]
timestamp: 2026-12-01T14:00:34.256807+00:00
source: agentmemory
session_id: local-2180d142f551bc49eda59f2b923f7ed954682fe716300c69c2f10d543ea85dec
importance: 7
confidence: 1
---
# Summary

The user queried the 'macos-integrations' skill, revealing a comprehensive suite of tools for interacting with the Apple ecosystem. This includes critical troubleshooting knowledge for BlueBubbles (loop prevention and networking) and macOS system services like Launchd and Time Machine.

## Facts
- Integrations include iMessage (via imsg CLI), BlueBubbles Gateway, Apple Notes (via memo CLI), Reminders (via remindctl/osascript), FindMy, Launchd, and Time Machine.
- BlueBubbles Gateway requires specific auth variables and has a known IPv4/IPv6 webhook binding trap.
- BlueBubbles on macOS Tahoe requires a SIP+dylib fix.
- Launchd management involves specific pitfalls like emoji menu bar titles and symlink write failures.
- Time Machine troubleshooting covers APFS purgeable-space discrepancies and tmutil syntax.
- Computer Use capability allows background desktop driving (mouse/keyboard) without stealing focus.

## Concepts
- macOS automation
- BlueBubbles gateway
- launchd plists
- iMessage CLI
- APFS purgeable space
- macOS computer use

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
