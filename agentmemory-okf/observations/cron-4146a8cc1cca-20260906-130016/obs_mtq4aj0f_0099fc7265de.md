---
type: CommandRun
title: Check last email triage run timestamp
description: Reading ~/.hermes/email-triage-lastrun.txt
resource: agentmemory://observation/obs_mtq4aj0f_0099fc7265de
tags: ["email triage", "timestamp tracking", "hermes", "commandrun"]
timestamp: 2026-09-06T18:00:28.093029+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_130016
importance: 2
confidence: 0.9
---
# Summary

The command checks the timestamp of the last successful email triage run via a local Hermes configuration file. This provides a baseline for determining how much work needs to be processed since the last run.

## Facts
- The last email triage execution occurred at 2026-09-06T16:31:58Z.

## Concepts
- email triage
- timestamp tracking
- hermes

## Files
- `~/.hermes/email-triage-lastrun.txt`

_Importance: 2 · Confidence: 0.9_
