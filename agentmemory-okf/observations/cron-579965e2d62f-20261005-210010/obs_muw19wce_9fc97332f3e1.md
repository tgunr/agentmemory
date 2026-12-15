---
type: FileRead
title: Read Apple Reminders integration guide
description: Reviewing macos-integrations documentation
resource: agentmemory://observation/obs_muw19wce_9fc97332f3e1
tags: ["macOS integration", "remindctl", "EventKit", "TCC permissions", "CLI automation", "fileread"]
timestamp: 2026-10-06T02:02:19.257818+00:00
source: agentmemory
session_id: cron_579965e2d62f_20261005_210010
importance: 5
confidence: 1
---
# Summary

The agent read the integration guide for Apple Reminders to understand how to manage tasks via `remindctl`. This includes command syntax, date formats, and critical troubleshooting info regarding macOS TCC permissions.

## Facts
- Integration uses `remindctl` CLI tool (installed via `brew install steipete/tap/remindctl`)
- Distinguishes between `--due` (due date) and `--alarm` (notification trigger)
- TCC permissions bind to the `remindctl` binary, not the shell/interpreter
- Supports JSON output for programmatic parsing via `--json` flag
- Requires clarification when user says "remind me" (Apple Reminders vs agent cronjob)

## Concepts
- macOS integration
- remindctl
- EventKit
- TCC permissions
- CLI automation

## Files
- `references/apple-reminders.md`

_Importance: 5 · Confidence: 1_
