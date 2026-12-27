---
type: CommandRun
title: Hermes cron runs query reveals connection errors for job 4146a8cc1cca
description: Terminal command hermes cron runs 4146a8cc1cca --limit 20
resource: agentmemory://observation/obs_mumzmk4d_f979cd370060
tags: ["Hermes cron", "cron job monitoring", "connection error", "builtin source", "commandrun"]
timestamp: 2026-09-29T18:06:15.129971+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 5
confidence: 1
---
# Summary

A terminal command queried Hermes cron runs for job 4146a8cc1cca, showing one currently running instance and a streak of failed runs caused by connection errors spanning from early morning to midday CDT on September 29, 2026. All runs originate from builtin sources.

## Facts
- Job ID 4146a8cc1cca has one running run (340ea619...) started 2026-09-29T13:00:49.087477-05:00
- Multiple consecutive runs failed with RuntimeError: Connection error between 06:56 and 12:30 CDT on 2026-09-29
- All runs have source=builtin
- Command exit code was 0 with no error

## Concepts
- Hermes cron
- cron job monitoring
- connection error
- builtin source

_Importance: 5 · Confidence: 1_
