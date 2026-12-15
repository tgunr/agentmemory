---
type: CommandRun
title: Check last email triage run timestamp
description: Querying hermes configuration for task history
resource: agentmemory://observation/obs_mtpm2v4m_2676afadf809
tags: ["email triage", "task scheduling", "timestamp tracking", "commandrun"]
timestamp: 2026-09-06T09:30:37.456633+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_043022
importance: 2
confidence: 0.9
---
# Summary

The command checks the timestamp of the most recent email triage execution. This is used to determine the starting point for the current triage cycle and avoid redundant processing.

## Facts
- Last run timestamp: 2026-09-06T06:01:40Z
- File location: ~/.hermes/email-triage-lastrun.txt

## Concepts
- email triage
- task scheduling
- timestamp tracking

## Files
- `~/.hermes/email-triage-lastrun.txt`

_Importance: 2 · Confidence: 0.9_
