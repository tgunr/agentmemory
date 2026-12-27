---
type: CommandRun
title: Listed cron jobs from Hermes configuration
description: Terminal command read and printed scheduled backup job details
resource: agentmemory://observation/obs_mxu8quq1_16f0c339afdc
tags: ["cron jobs", "scheduled tasks", "JSON configuration", "commandrun"]
timestamp: 2026-12-19T09:55:02.281915+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 5
confidence: 1
---
# Summary

A terminal command parsed the Hermes cron jobs JSON file and printed the configured scheduled tasks. The output reveals a single monthly backup system check job scheduled for the 15th of each month at 10:00, currently enabled. This confirms the Hermes system has automated backup maintenance configured.

## Facts
- Command read /home/davec/.hermes/profiles/systems/cron/jobs.json via python3
- One job found: id 90fe00e4e84b, name backup-system-monthly-check
- Schedule expression: 0 10 15 * * * (monthly on 15th at 10:00)
- Job is enabled: True
- Command exited with code 0, no error

## Concepts
- cron jobs
- scheduled tasks
- JSON configuration

## Files
- `/home/davec/.hermes/profiles/systems/cron/jobs.json`

_Importance: 5 · Confidence: 1_
