---
type: FileRead
title: Read macOS Integrations Reference
description: Exploring apple-reminders.md for remindctl usage
resource: agentmemory://observation/obs_mvv1hopw_ce08d9733d40
tags: ["remindctl", "macOS EventKit", "TCC permissions", "CLI automation", "fileread"]
timestamp: 2026-10-30T14:00:18.785195+00:00
source: agentmemory
session_id: local-322dca4000fd653e6f1fda146974665f38b61e17af9f79333d32b15327b89fdc
importance: 5
confidence: 1
---
# Summary

The agent retrieved documentation for the `macos-integrations` skill, specifically regarding Apple Reminders. This provides the necessary command syntax and critical troubleshooting information regarding TCC permissions and the distinction between due dates and alarms.

## Facts
- Uses `remindctl` CLI tool to manage Apple Reminders via EventKit.
- Prerequisite: `brew install steipete/tap/remindctl`.
- Distinguishes between `--due` (due date) and `--alarm` (notification trigger time).
- TCC permissions apply to the `remindctl` binary itself, not the calling shell or interpreter.
- Supports JSON output via `--json` flag for programmatic parsing.

## Concepts
- remindctl
- macOS EventKit
- TCC permissions
- CLI automation

## Files
- `references/apple-reminders.md`

_Importance: 5 · Confidence: 1_
