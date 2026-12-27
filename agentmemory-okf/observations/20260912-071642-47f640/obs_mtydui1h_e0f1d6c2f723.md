---
type: FileRead
title: Listed Hermes cron jobs from jobs.json
description: Inspected ~/.hermes/cron/jobs.json to enumerate scheduled jobs
resource: agentmemory://observation/obs_mtydui1h_e0f1d6c2f723
tags: ["cron scheduling", "job configuration", "Hermes cron", "fileread"]
timestamp: 2026-09-12T12:50:05.904541+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 4
confidence: 1
---
# Summary

Read and parsed the Hermes cron jobs configuration file, printing each job's id, name, schedule, script, and enabled flag. All ten configured jobs are currently enabled, covering daily audits, mirrors, briefings, mail monitoring, reminders, usage metering, and a one-time HF cache cleanup.

## Facts
- All 10 jobs are enabled
- Daily Unfinished-Session Audit runs at 0 2 * * * using unfinished_session_audit.py
- agentmemory-okf-mirror and hermes-conversations-okf-mirror run at 0 3 * * *
- nightly-okf-index runs at 17 3 * * *
- Morning briefing runs at 0 8 * * *
- Important-mail monitor runs every 30 minutes (*/30 * * * *)
- Evening wind-down runs at 0 21 * * *
- Workday start reminder runs at 0 9 * * 1-5 (weekdays)
- Kilo usage meter runs every 5 minutes using kilo_usage.py
- Delete old HF cache backup is a one-time job at 2026-09-12T12:02:55.750269-05:00

## Concepts
- cron scheduling
- job configuration
- Hermes cron

## Files
- `~/.hermes/cron/jobs.json`

_Importance: 4 · Confidence: 1_
