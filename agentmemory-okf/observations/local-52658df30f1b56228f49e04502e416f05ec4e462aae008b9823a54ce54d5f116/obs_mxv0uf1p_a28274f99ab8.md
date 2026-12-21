---
type: CommandRun
title: Listed 10 cron jobs from Hermes jobs.json
description: Scheduled maintenance and reminder jobs displayed
resource: agentmemory://observation/obs_mxv0uf1p_a28274f99ab8
tags: ["cron jobs", "scheduled tasks", "Hermes automation", "~/.hermes/cron/jobs.json", "commandrun"]
timestamp: 2026-12-19T23:01:37.837614+00:00
source: agentmemory
session_id: local-52658df30f1b56228f49e04502e416f05ec4e462aae008b9823a54ce54d5f116
importance: 4
confidence: 1
---
# Summary

A terminal command inspected the Hermes cron jobs configuration file, revealing 10 scheduled jobs including nightly OKF mirrors, daily briefings, reminders, and a mail monitor. The output confirms the cron system is operational with schedules managed by the hermes cron framework.

## Facts
- Terminal command ran successfully (exit_code 0, duration 626ms)
- ~/.hermes/cron/jobs.json contains a list of 10 cron jobs
- Jobs include OKF mirrors, nightly index, morning/evening briefings, workday reminder, shared-skills-sync, prune-request-dumps, and Important-mail monitor
- Schedules range from every hour (0 * * * *) to specific daily times (e.g., 0 2 * * *, 0 3 * * *, 17 3 * * *, 0 6 * * *, 0 8 * * *, 0 17 * * *) and weekday-only (0 9 * * 1-5)
- macOS note: Reminders write-back uses osascript and only works on Mac

## Concepts
- cron jobs
- scheduled tasks
- Hermes automation
- ~/.hermes/cron/jobs.json

## Files
- `/home/davec/.hermes/cron/jobs.json`

_Importance: 4 · Confidence: 1_
