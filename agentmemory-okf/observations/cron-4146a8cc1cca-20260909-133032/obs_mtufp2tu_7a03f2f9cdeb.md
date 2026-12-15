---
type: CommandRun
title: Check last email triage run timestamp
description: Verifying the execution time of the previous triage task
resource: agentmemory://observation/obs_mtufp2tu_7a03f2f9cdeb
tags: ["email triage", "task scheduling", "timestamp verification", "commandrun"]
timestamp: 2026-09-09T18:30:47.439130+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_133032
importance: 2
confidence: 0.9
---
# Summary

The command checks the contents of the email-triage-lastrun.txt log file and compares it to the current UTC time. This is used to determine the interval since the last triage operation.

## Facts
- The last recorded email triage run was at 2026-09-09T18:01:33Z.
- Current system time is 2026-09-09T18:30:47Z.

## Concepts
- email triage
- task scheduling
- timestamp verification

## Files
- `~/.hermes/email-triage-lastrun.txt`

_Importance: 2 · Confidence: 0.9_
