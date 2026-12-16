---
type: CommandRun
title: Check last email triage run timestamp
description: Inspecting the Hermes email triage history
resource: agentmemory://observation/obs_mtueme4p_fe045be5c699
tags: ["email triage", "job scheduling", "Hermes", "commandrun"]
timestamp: 2026-09-09T18:00:42.494278+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_130027
importance: 2
confidence: 1
---
# Summary

The command retrieved the timestamp of the most recent email triage execution to determine how much time has elapsed since the last run. This is likely part of a scheduling or state-check routine for the Hermes email system.

## Facts
- The last recorded email triage run was at 2026-09-09T17:31:16Z.
- The current system time is 2026-09-09T18:00:42Z.
- The triage history is stored in ~/.hermes/email-triage-lastrun.txt.

## Concepts
- email triage
- job scheduling
- Hermes

## Files
- `~/.hermes/email-triage-lastrun.txt`

_Importance: 2 · Confidence: 1_
