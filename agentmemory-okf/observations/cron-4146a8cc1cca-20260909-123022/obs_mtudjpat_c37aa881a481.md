---
type: CommandRun
title: Check last email triage run timestamp
description: Reading the status file for the email-triage process
resource: agentmemory://observation/obs_mtudjpat_c37aa881a481
tags: ["task scheduling", "timestamp monitoring", "email triage", "commandrun"]
timestamp: 2026-09-09T17:30:37.395019+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_123022
importance: 2
confidence: 0.9
---
# Summary

The command checks the contents of the email-triage-lastrun.txt file to determine when the last triage process occurred. This helps establish the interval since the last execution for scheduling or monitoring purposes.

## Facts
- The last recorded run timestamp is 2026-09-09T17:01:03Z.
- Current UTC time is 2026-09-09T17:30:37Z.

## Concepts
- task scheduling
- timestamp monitoring
- email triage

## Files
- `~/.hermes/email-triage-lastrun.txt`

_Importance: 2 · Confidence: 0.9_
