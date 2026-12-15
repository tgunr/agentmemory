---
type: FileRead
title: Read macOS Reminders Integration Reference
description: Reviewing usage instructions for remindctl
resource: agentmemory://observation/obs_mvzf8ht3_0b2c2c4d39df
tags: ["macOS integrations", "remindctl", "TCC permissions", "EventKit", "CLI automation", "fileread"]
timestamp: 2026-11-02T15:36:09.250055+00:00
source: agentmemory
session_id: local-3127f23d8f7a7ba63ee6aa71ae7cfc509fb07d6b79959b6d3e431aa0985ccb9d
importance: 5
confidence: 1
---
# Summary

The agent retrieved the reference documentation for the macos-integrations skill. This document details how to use the `remindctl` CLI tool to create, view, and manage Apple Reminders, including critical nuances regarding TCC permissions and the distinction between due dates and alarms.

## Facts
- Uses `remindctl` (via brew) to manage Apple Reminders.
- Distinguishes between `--due` (due date) and `--alarm` (notification trigger) flags.
- Requires macOS and Reminders.app permissions.
- TCC permissions bind to the `remindctl` binary, not the shell or Python interpreter.
- Supports JSON output via `--json` for reliable programmatic parsing.

## Concepts
- macOS integrations
- remindctl
- TCC permissions
- EventKit
- CLI automation

## Files
- `references/apple-reminders.md`

_Importance: 5 · Confidence: 1_
