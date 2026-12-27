---
type: CommandRun
title: SQLite query on Hermes cron deliveries database
description: Inspected delivery status counts and sample rows from ~/.hermes/cron/deliveries.db
resource: agentmemory://observation/obs_my2bdmwz_4906cabd65ac
tags: ["SQLite database query", "cron delivery status tracking", "Hermes cron deliveries", "commandrun"]
timestamp: 2026-12-25T01:30:53.891380+00:00
source: agentmemory
session_id: local-a8b84040e9ec95f33ea5dbb3be64d33f8f69557a38907a7d7e24a799c847250d
importance: 3
confidence: 1
---
# Summary

A read-only SQLite query was executed against the Hermes cron deliveries database to inspect delivery status distribution and sample recent rows. The results show 232 total deliveries (219 successful non-failure, 12 successful failure-related, 1 failed), with all sampled rows having minimal job_json/content and delivered status from December 24, 2026. No errors occurred; the command completed successfully.

## Facts
- Command ran sqlite3 on ~/.hermes/cron/deliveries.db with exit_code 0 and duration 108ms
- Aggregated results: delivered/for_failure=0 count=219, delivered/for_failure=1 count=12, failed/for_failure=1 count=1
- Sample rows show execution_id, job_json length=2, content length=0, status=delivered, timestamps on 2026-12-24 in -06:00 timezone
- Task ID: cron:4146a8cc1cca:420240694a4047909587d92fb1bca5c7

## Concepts
- SQLite database query
- cron delivery status tracking
- Hermes cron deliveries

## Files
- `~/.hermes/cron/deliveries.db`

_Importance: 3 · Confidence: 1_
