---
type: CommandRun
title: Listed ~/.hermes/cron directory contents
description: Cron scheduler state inspection
resource: agentmemory://observation/obs_my0qjwgq_743f036c7054
tags: ["cron scheduler", "lock files", "email triage", "state management", "commandrun"]
timestamp: 2026-12-23T23:00:08.090556+00:00
source: agentmemory
session_id: local-f9017372f373708e5767e03d8ff062c6f9f9c245f3fa25a2de2633c1188b58ab
importance: 3
confidence: 1
---
# Summary

Inspected the Hermes cron scheduler's state directory. It contains lock files for individual cron jobs, a deliveries database, dispatch-held tracking, and email triage state files, indicating an active cron system with email inbox triage functionality.

## Facts
- Command: ls -la ~/.hermes/cron 2>/dev/null | head -30
- Directory contains numerous .fire-* lock files (cron job locks) dating from Jun 2026 to Dec 2026
- .jobs.lock and .tick.lock present for job scheduling coordination
- admissions/ subdirectory exists
- deliveries.db SQLite database (131072 bytes) present
- dispatch_held.json present (90 bytes)
- email-inbox-triage/ subdirectory and email-inbox-triage.state.json present
- email-triage-lastrun and email-triage-state.json state files present
- catch_up_occurrences file present (3 bytes)
- Exit code 0, no errors, duration 83ms

## Concepts
- cron scheduler
- lock files
- email triage
- state management

## Files
- `~/.hermes/cron`

_Importance: 3 · Confidence: 1_
