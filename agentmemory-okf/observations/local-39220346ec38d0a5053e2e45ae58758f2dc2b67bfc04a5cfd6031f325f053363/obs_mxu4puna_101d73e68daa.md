---
type: CommandRun
title: Cron triage query fails: missing job_id column
description: terminal command inspected last run and deliveries DB
resource: agentmemory://observation/obs_mxu4puna_101d73e68daa
tags: ["SQLite database schema", "cron job", "email inbox triage", "commandrun"]
timestamp: 2026-12-19T08:02:17.062587+00:00
source: agentmemory
session_id: local-39220346ec38d0a5053e2e45ae58758f2dc2b67bfc04a5cfd6031f325f053363
importance: 4
confidence: 1
---
# Summary

A terminal command checked the email-inbox-triage cron last run time and queried the deliveries database for triage-related jobs. The last run was 2026-08-29T10:01:50-0500, but the SQLite query errored because the deliveries table has no job_id column, indicating a schema mismatch or outdated query.

## Facts
- Command ran in ~/.hermes/cron: cat email-inbox-triage/last_run.txt then sqlite3 deliveries.db query for triage jobs
- last_run.txt contains timestamp 2026-08-29T10:01:50-0500
- SQLite query failed: "no such column: job_id" on table deliveries
- Tool status ok, exit_code 0, duration 128 ms
- Task ID: cron:4146a8cc1cca:7676dc0710c14b098ab3207fdcf4e9d5

## Concepts
- SQLite database schema
- cron job
- email inbox triage

## Files
- `~/.hermes/cron/email-inbox-triage/last_run.txt`
- `~/.hermes/cron/deliveries.db`

_Importance: 4 · Confidence: 1_
