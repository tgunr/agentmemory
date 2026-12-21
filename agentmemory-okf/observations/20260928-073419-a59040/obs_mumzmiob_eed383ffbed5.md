---
type: CommandRun
title: hermes cron list shows scheduled jobs with recurring failures
description: Terminal command listing active cron jobs and their recent execution status
resource: agentmemory://observation/obs_mumzmiob_eed383ffbed5
tags: ["cron jobs", "scheduled task monitoring", "hermes CLI", "HTTP 429 rate limiting", "connection error", "commandrun"]
timestamp: 2026-09-29T18:06:13.258429+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 5
confidence: 1
---
# Summary

The hermes cron list command was executed to inspect scheduled jobs. The output reveals three jobs with recurring failures: two connection errors and one HTTP 429 rate-limiting error, while several other jobs completed successfully. The Important-mail monitor job is currently running despite 12 consecutive prior failures, indicating an operational issue requiring attention.

## Facts
- Command: hermes cron list (timeout 60s)
- Multiple active scheduled jobs listed with IDs, schedules, next run times, and delivery mode local
- Job hermes-conversations-okf-mirror (4b310d35c4fd) failing with RuntimeError: Connection error, 5 failures in a row
- Job nightly-okf-index (df2ba22a5941) failing with RuntimeError: HTTP 429: Provider returned error, 2 failures in a row
- Job Important-mail monitor (4146a8cc1cca) failing with RuntimeError: Connection error, 12 failures in a row, currently running execution 340ea619d2fa40a6951ca5a3d1ca20b8
- Other jobs (Daily Unfinished-Session Audit, agentmemory-okf-mirror, Morning briefing, Evening wind-down, Workday start reminder, Kilo usage meter) last run marked ok
- Timezone displayed as -05:00; schedules include daily, hourly, every 5m, and */30 minute patterns

## Concepts
- cron jobs
- scheduled task monitoring
- hermes CLI
- HTTP 429 rate limiting
- connection error

_Importance: 5 · Confidence: 1_
