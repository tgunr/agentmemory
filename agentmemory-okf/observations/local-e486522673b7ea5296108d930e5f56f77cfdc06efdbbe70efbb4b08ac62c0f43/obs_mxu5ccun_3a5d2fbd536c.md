---
type: CommandRun
title: List cron jobs from Hermes system config
description: Terminal python command read jobs.json and printed job details
resource: agentmemory://observation/obs_mxu5ccun_3a5d2fbd536c
tags: ["cron job", "system profile", "JSON config", "terminal command execution", "commandrun"]
timestamp: 2026-12-19T08:19:47.087347+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 3
confidence: 1
---
# Summary

A terminal command inspected the Hermes cron job configuration stored in jobs.json. It returned a single enabled monthly backup system check job scheduled for the 15th of each month at 10:00, confirming the job exists and is active.

## Facts
- Executed python3 to load /home/davec/.hermes/profiles/systems/cron/jobs.json and iterate jobs
- Found 1 cron job: id 90fe00e4e84b, enabled True, name backup-system-monthly-check
- Schedule: kind cron, expr 0 10 15 * * *, display 0 10 15 * * * (monthly on 15th at 10:00)
- Exit code 0, no error; command was flagged for -c script execution and auto-approved by saved 'always' approval

## Concepts
- cron job
- system profile
- JSON config
- terminal command execution

## Files
- `/home/davec/.hermes/profiles/systems/cron/jobs.json`

_Importance: 3 · Confidence: 1_
