---
type: CommandRun
title: Inspected Hermes cron directory and job state files
description: Listed ~/.hermes/cron/ and printed JSON contents of state and job definition files
resource: agentmemory://observation/obs_mu6y3mif_d23c7c1bf324
tags: ["cron jobs", "Hermes cron scheduler", "scheduled tasks", "状態ファイル", "commandrun"]
timestamp: 2026-09-18T12:39:13.332676+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 5
confidence: 1
---
# Summary

A terminal command listed the Hermes cron directory and dumped the JSON contents of its state and job files. The output reveals scheduled automation jobs with cron expressions, last-run timestamps, and state files tracking email triage progress, indicating an active local task scheduler.

## Facts
- Directory ~/.hermes/cron/ contains .fire-*.lock files and JSON state/job files
- email-inbox-triage.state.json: last_run_utc 2026-08-29T16:30:31Z, highest_id_seen 111925, 10 messages scanned, 0 qualified
- email-triage-state.json: last_run 2026-08-23T05:04:38, 60 unread total (iCloud/DIY folder), matches 0, noted as HomemadeTools.net newsletters
- jobs.json defines scheduled jobs including "Daily Unfinished-Session Audit" (id 6be6f050b670, script unfinished_session_audit.py, cron 0 2 * * *, next_run 2026-09-19T02:00:00-05:00, last status ok, 59 completed runs)
- jobs.json defines "agentmemory-okf-mirror" (id 9dfd463ca7d0) which runs bash /Volumes/AI/agentmemory-hooks/mirror-okf.sh

## Concepts
- cron jobs
- Hermes cron scheduler
- scheduled tasks
- 状態ファイル

## Files
- `/Users/davec/.hermes/cron/jobs.json`
- `/Users/davec/.hermes/cron/email-inbox-triage.state.json`
- `/Users/davec/.hermes/cron/email-triage-state.json`

_Importance: 5 · Confidence: 1_
