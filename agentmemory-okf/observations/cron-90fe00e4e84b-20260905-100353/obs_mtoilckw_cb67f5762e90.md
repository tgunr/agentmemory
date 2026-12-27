---
type: FileRead
title: Read Hermes cron job configuration
description: Inspected /Users/davec/.hermes/profiles/systems/cron/jobs.json
resource: agentmemory://observation/obs_mtoilckw_cb67f5762e90
tags: ["cron job scheduling", "backup health check", "Hermes profile automation", "Telegram delivery error", "fileread"]
timestamp: 2026-09-05T15:05:15.245395+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 2
confidence: 1
---
# Summary

The configuration file contains one scheduled backup health-check job. Its last run succeeded, but delivery failed on Telegram because the chat was not found, which may need attention for future alerts.

## Facts
- The file defines a single cron job named backup-system-monthly-check with id 90fe00e4e84b.
- The job prompt asks to run a backup system health check: verify sanoid timer active, syncoid not hung, tank pool OK, and rsync.net space healthy; send a macOS sticky alert and email to davec@polymicro.net with a report.
- The job runs python3 /Users/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py and has no_agent set to false.
- Its cron expression is 0 10 15 * * * and next_run_at is 2026-09-15T10:00:00-05:00; last_run_at is 2026-07-17T12:49:51.838387-05:00.
- The job is enabled and in state scheduled; last_status is ok, but last_delivery_error reports a Telegram send failure: Chat not found.
- Provider/model snapshots are kilocode and kilo-auto/efficient, delivery is set to all, and updated_at is 2026-09-05T10:04:53.030333-05:00.

## Concepts
- cron job scheduling
- backup health check
- Hermes profile automation
- Telegram delivery error

## Files
- `/Users/davec/.hermes/profiles/systems/cron/jobs.json`

_Importance: 2 · Confidence: 1_
