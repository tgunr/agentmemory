---
type: CommandRun
title: List Hermes cron jobs
description: Checking specific scheduled tasks in ~/.hermes
resource: agentmemory://observation/obs_mtzdvfhz_ba38911e8054
tags: ["cron jobs", "disk space exhaustion", "pyenv shims", "hermes cron", "commandrun"]
timestamp: 2026-09-13T05:38:35.444453+00:00
source: agentmemory
session_id: 20260913_003358_913bc6
importance: 6
confidence: 1
---
# Summary

The user attempted to list specific Hermes cron jobs. While the jobs were successfully retrieved, the command output reveals critical system issues including a full disk (No space left on device) and permission issues with pyenv shims.

## Facts
- Morning briefing scheduled for 08:00 daily via google-workspace
- Important-mail monitor scheduled every 30 minutes via email-inbox-triage
- Workday start reminder scheduled for 09:00 Mon-Fri
- System error: No space left on device (mktemp failed)
- System error: pyenv cannot rehash (shims not writable)

## Concepts
- cron jobs
- disk space exhaustion
- pyenv shims
- hermes cron

## Files
- `~/.hermes`

_Importance: 6 · Confidence: 1_
