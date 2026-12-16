---
type: CommandRun
title: Check email triage last run timestamp
description: Reading the Hermes last run log file
resource: agentmemory://observation/obs_mtptldfb_ac4665d06513
tags: ["email triage", "timestamp tracking", "commandrun"]
timestamp: 2026-09-06T13:00:58.293902+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_080045
importance: 2
confidence: 0.9
---
# Summary

The command checks for the existence of the email triage tracker file and reads its contents. This establishes the baseline for when the email triage process last executed.

## Facts
- File location: ~/.hermes/email-triage-lastrun.txt
- Last run timestamp: 2026-09-06T06:01:40Z

## Concepts
- email triage
- timestamp tracking

## Files
- `~/.hermes/email-triage-lastrun.txt`

_Importance: 2 · Confidence: 0.9_
