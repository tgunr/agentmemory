---
type: discovery
title: Knowledge Retrieval: macOS Reminders Integration
description: Reviewing documentation for remindctl usage
resource: agentmemory://observation/obs_mwz3zcgc_7ff0eef540a0
tags: ["macOS integrations", "remindctl", "Apple Reminders", "command line interface", "discovery"]
timestamp: 2026-11-27T15:00:48.972376+00:00
source: agentmemory
session_id: local-aa885a835849a59d1e60d10489cb5adfb6225048ff2dff5bdaed1457f0929a1d
importance: 5
confidence: 1
---
# Summary

The agent retrieved documentation regarding the `remindctl` tool for managing Apple Reminders on macOS. This information is critical for differentiating between agent-led scheduling (cron) and user-facing personal reminders that sync to mobile devices.

## Facts
- Use `remindctl` via Homebrew (`steipete/tap/remindctl`) to manage Apple Reminders.
- `--due` sets the due date, while `--alarm` sets the notification trigger time.
- Reminders sync via iCloud to iOS devices.
- Supported date formats: relative (today, tomorrow), YYYY-MM-DD, and ISO 8601.
- `remindctl today --json` is recommended for verifying exact due vs alarm times.

## Concepts
- macOS integrations
- remindctl
- Apple Reminders
- command line interface

## Files
- `references/apple-reminders.md`

_Importance: 5 · Confidence: 1_
