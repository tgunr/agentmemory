---
type: CommandRun
title: Grep for launchd-wrapper/iii references timed out
description: Search across ~/.hermes scripts/hooks/cron and ~/.agentmemory
resource: agentmemory://observation/obs_mxvxmd3u_5b9e6898f61e
tags: ["launchd wrapper", "cron subsystem", "commandrun"]
timestamp: 2026-12-20T14:19:09.400800+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 3
confidence: 1
---
# Summary

The combined grep over ~/.hermes and ~/.agentmemory hung for the full 180s timeout, producing no matches. The directory listings succeeded and reveal cron state files for both the develop profile and global cron subsystem. The search needs to be narrowed (exclude ~/.agentmemory or use fixed strings with --include) to avoid the timeout.

## Facts
- Command timed out after 180s (grep over large trees, likely ~/.agentmemory)
- ~/.hermes/profiles/develop/cron/ contains: executions.db, output/, ticker_heartbeat, ticker_last_success
- ~/.hermes/cron/ contains: admissions/, catch_up_occurrences/, deliveries.db, dispatch_held.json, email-inbox-triage, email-inbox-triage.state.json, email-triage-lastrun, email-triage-state.json, executions.db, inbox_triage_lastrun
- No grep results printed before timeout

## Concepts
- launchd wrapper
- cron subsystem

## Files
- `~/.hermes/profiles/develop/cron/`
- `~/.hermes/cron/`

_Importance: 3 · Confidence: 1_
