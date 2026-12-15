---
type: CommandRun
title: Check last email triage run timestamp
description: Inspecting the Hermes email triage log
resource: agentmemory://observation/obs_mtxw0xiy_94372d5d1b37
tags: ["job scheduling", "timestamp tracking", "email triage", "commandrun"]
timestamp: 2026-09-12T04:31:12.823764+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_233056
importance: 2
confidence: 0.9
---
# Summary

The command checks the timestamp of the most recent email triage process execution. This helps determine the interval since the last run and establishes a baseline for scheduling or debugging.

## Facts
- Last run recorded in ~/.hermes/email-triage-lastrun.txt was 2026-09-12T04:02:48Z
- Current system time is 2026-09-12T04:31:12Z

## Concepts
- job scheduling
- timestamp tracking
- email triage

## Files
- `~/.hermes/email-triage-lastrun.txt`

_Importance: 2 · Confidence: 0.9_
