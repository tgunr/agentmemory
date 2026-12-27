---
type: CommandRun
title: Cron job inspection reveals two failing hermes jobs
description: Inspected /Users/davec/.hermes/cron/jobs.json for jobs matching IDs 4b310 and 4146a
resource: agentmemory://observation/obs_muuww9ia_f2f21944424b
tags: ["hermes cron jobs", "scheduled task monitoring", "connection error", "cronjob", "commandrun"]
timestamp: 2026-10-05T07:11:58.495289+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 5
confidence: 1
---
# Summary

A code execution command inspected the hermes cron jobs JSON file and printed details for two jobs whose IDs match 4b310 or 4146a. The "hermes-conversations-okf-mirror" job is scheduled but failing with connection errors (streak of 10), while the "Important-mail monitor" email triage job is paused after 13 consecutive failures. This reveals that both automated maintenance and email monitoring workflows are currently unhealthy due to connection issues.

## Facts
- Job 4b310d35c4fd "hermes-conversations-okf-mirror": nightly cron (0 3 * * *), exports ~/.hermes/state.db to OKF bundle, state=scheduled, failure_streak=10, last_status=error, last_error="RuntimeError: Connection error.", next_run_at=2026-10-05T03:00:00-05:00, repeat.completed=77, model=Qwen3.5-0.8B-BF16, provider=llamacpp
- Job 4146a8cc1cca "Important-mail monitor": cron every 30 mins (*/30 * * * *), skill=email-inbox-triage, state=paused, failure_streak=13, last_status=error, last_error="RuntimeError: Connection error.", paused_at=2026-09-29T13:06:41.592846-05:00, next_run_at=2026-09-29T13:30:00-05:00, repeat.completed=985, model=Qwen3.5-0.8B-BF16, provider=llamacpp
- Both jobs show connection errors and elevated failure streaks; job 4b310 was dispatched late by 9.8s on 2026-10-04
- Recent output files for 4b310: 2026-10-04_03-05-22.md, 2026-10-03_07-10-26.md, 2026-10-02_03-06-28.md in ~/.hermes/cron/output/4b310d35c4fd/

## Concepts
- hermes cron jobs
- scheduled task monitoring
- connection error
- cronjob

## Files
- `/Users/davec/.hermes/cron/jobs.json`
- `/Users/davec/.hermes/cron/output/4b310d35c4fd/`

_Importance: 5 · Confidence: 1_
