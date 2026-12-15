---
type: discovery
title: Reference documentation for Apple Reminders integration
description: Viewing macos-integrations skill guide
resource: agentmemory://observation/obs_mvtm2apl_1dfb7a9053ad
tags: ["macOS TCC permissions", "EventKit", "CLI automation", "remindctl", "macOS integrations", "discovery"]
timestamp: 2026-10-29T14:00:40.374402+00:00
source: agentmemory
session_id: local-851693b5d21cf496bb905553a19bd6d8c14048d88e7fe386592d335b133ddb0c
importance: 5
confidence: 1
---
# Summary

The agent retrieved the integration guide for Apple Reminders. This documentation provides specific CLI commands for managing reminders, handling due dates vs alarms, and critical troubleshooting information regarding macOS TCC permissions.

## Facts
- Uses `remindctl` CLI tool (installed via `brew install steipete/tap/remindctl`)
- Distinguishes between `--due` (due date) and `--alarm` (notification trigger time)
- Requires macOS and Reminders.app
- TCC permissions are bound to the `remindctl` binary, not the invoking shell/interpreter
- Supports JSON output via `--json` for programmatic parsing

## Concepts
- macOS TCC permissions
- EventKit
- CLI automation
- remindctl
- macOS integrations

## Files
- `references/apple-reminders.md`

_Importance: 5 · Confidence: 1_
