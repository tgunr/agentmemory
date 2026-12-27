---
type: CommandRun
title: Inspected Hermes cron job schedules
description: Terminal grep on /Users/davec/.hermes/cron/jobs.json
resource: agentmemory://observation/obs_my326x0f_3929d7ce7efd
tags: ["cron scheduling", "Hermes cron jobs", "job configuration", "commandrun"]
timestamp: 2026-12-25T14:01:30.015409+00:00
source: agentmemory
session_id: local-9ac07652da10c3ac2e428c7d6a8dd011892e5f5ba86408c28845cd6de3453f42
importance: 3
confidence: 1
---
# Summary

A terminal command inspected the Hermes cron jobs configuration file to list all schedule definitions. The output revealed four scheduled jobs, including one that runs unfinished_session_audit.py daily at 02:00 with no_agent enabled, and three others scheduled at 03:00 or 03:17 with no script assigned. The query completed without errors.

## Facts
- Command searched for "schedule" entries with context in /Users/davec/.hermes/cron/jobs.json
- Found 4 cron schedule entries with expressions: "0 2 * * *", "0 3 * * *", "0 3 * * *", "17 3 * * *"
- One job runs script "unfinished_session_audit.py" with no_agent: true at 02:00 daily
- Other jobs have null script and no_agent: false
- Command completed successfully with exit_code 0 and no error

## Concepts
- cron scheduling
- Hermes cron jobs
- job configuration

## Files
- `/Users/davec/.hermes/cron/jobs.json`

_Importance: 3 · Confidence: 1_
