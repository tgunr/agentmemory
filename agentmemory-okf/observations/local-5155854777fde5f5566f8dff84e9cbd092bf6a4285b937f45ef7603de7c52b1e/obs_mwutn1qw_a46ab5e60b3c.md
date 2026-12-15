---
type: discovery
title: Skill Discovery: macos-integrations
description: Detailed overview of macOS and Apple ecosystem integrations
resource: agentmemory://observation/obs_mwutn1qw_a46ab5e60b3c
tags: ["macOS automation", "BlueBubbles gateway", "launchd plists", "Apple ecosystem integrations", "mode-based service manager pattern", "macOS Computer Use", "discovery"]
timestamp: 2026-11-24T15:00:14.360438+00:00
source: agentmemory
session_id: local-5155854777fde5f5566f8dff84e9cbd092bf6a4285b937f45ef7603de7c52b1e
importance: 5
confidence: 1
---
# Summary

The user queried the `macos-integrations` skill, revealing a comprehensive suite of tools for interacting with the Apple ecosystem. This includes specific troubleshooting knowledge for BlueBubbles, Apple Notes, Reminders, FindMy, and macOS background services via launchd.

## Facts
- Integration includes iMessage/SMS via `imsg` CLI (requires Full Disk Access).
- BlueBubbles gateway supports programmatic iMessage access via localhost:1234.
- BlueBubbles critical pitfalls: IPv4/IPv6 webhook binding issues and Tahoe self-answering loops.
- Apple Notes managed via `memo` CLI; Apple Reminders via `remindctl` or `osascript`.
- Launchd management includes pitfalls with volume symlinks and GUI app domain bootstrapping.
- Computer Use allows background desktop control (mouse/keyboard) without stealing focus.
- Menu bar apps use `rumps` and a mode-based service manager pattern.

## Concepts
- macOS automation
- BlueBubbles gateway
- launchd plists
- Apple ecosystem integrations
- mode-based service manager pattern
- macOS Computer Use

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

_Importance: 5 · Confidence: 1_
