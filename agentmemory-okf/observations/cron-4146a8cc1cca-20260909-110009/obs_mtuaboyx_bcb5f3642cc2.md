---
type: CommandRun
title: Check email triage last run timestamp
description: Checking the status of the last automated email triage task
resource: agentmemory://observation/obs_mtuaboyx_bcb5f3642cc2
tags: ["email triage", "task scheduling", "timestamp monitoring", "commandrun"]
timestamp: 2026-09-09T16:00:24.870886+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_110009
importance: 2
confidence: 1
---
# Summary

The command retrieves the timestamp of the last successful email triage process from a local configuration file. This is used to determine the interval between automated triage cycles.

## Facts
- The last email triage run was recorded at 2026-09-09T15:30:51Z
- The current system time is 2026-09-09T16:00:24Z
- The last run occurred approximately 30 minutes ago

## Concepts
- email triage
- task scheduling
- timestamp monitoring

## Files
- `~/.hermes/email-triage-lastrun.txt`

_Importance: 2 · Confidence: 1_
