---
type: CommandRun
title: Check last email triage run timestamp
description: Checking execution history in ~/.hermes/
resource: agentmemory://observation/obs_mtvinhym_41b5916bb05b
tags: ["email triage", "task scheduling", "commandrun"]
timestamp: 2026-09-10T12:41:18.760315+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_073356
importance: 2
confidence: 0.9
---
# Summary

The command checks when the email triage process last executed by reading a local log file. This helps determine the interval between triage cycles.

## Facts
- Last run timestamp recorded in ~/.hermes/email-triage-lastrun.txt was 2026-09-10T12:01:29Z
- Current system time is 2026-09-10 12:41:18

## Concepts
- email triage
- task scheduling

## Files
- `~/.hermes/email-triage-lastrun.txt`

_Importance: 2 · Confidence: 0.9_
