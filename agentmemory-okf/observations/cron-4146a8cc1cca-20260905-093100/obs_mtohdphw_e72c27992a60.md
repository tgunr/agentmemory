---
type: CommandRun
title: Check last email triage run timestamp
description: Querying .hermes/email-triage-lastrun.txt
resource: agentmemory://observation/obs_mtohdphw_e72c27992a60
tags: ["automated triage", "email processing", "timestamp tracking", "commandrun"]
timestamp: 2026-09-05T14:31:19.123053+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_093100
importance: 2
confidence: 0.9
---
# Summary

The system checked the timestamp of the last email triage operation stored in the user's hermes configuration directory. This helps determine the interval since the last automated processing task.

## Facts
- Last successful email triage run was at 2026-09-05T14:02:48Z

## Concepts
- automated triage
- email processing
- timestamp tracking

## Files
- `~/.hermes/email-triage-lastrun.txt`

_Importance: 2 · Confidence: 0.9_
