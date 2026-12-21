---
type: CommandRun
title: Cron doctor reported 3 job issues
description: Hermes cron health check exited with code 1 after reporting failures and a missed-fire warning
resource: agentmemory://observation/obs_mummou5i_45b649ebd41c
tags: ["cron health check", "scheduled job failures", "provider HTTP 429 rate limit", "connection error", "missed-fire catch-up", "commandrun"]
timestamp: 2026-09-29T12:04:06.431065+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 4
confidence: 1
---
# Summary

The cron diagnostic found two recent job failures and one missed-fire catch-up warning. The failures involve a connection error and an HTTP 429 provider error, while the reminder job warning should resolve after the next on-time scheduled fire.

## Facts
- Command `hermes cron doctor` exited with code 1 and reported 3 issues across 3 jobs.
- Job 4b310d35c4fd hermes-conversations-okf-mirror last run failed with RuntimeError: Connection error.
- Job df2ba22a5941 nightly-okf-index last run failed with RuntimeError: HTTP 429: Provider returned error.
- Job d83aeb5238b5 Workday start reminder last fire was a catch-up after a missed fire, scheduled 2026-09-14T09:00:00-05:00, 14d 21h late; the warning clears at the next on-time fire.
- Tool output advised reviewing the findings and running `hermes cron doctor` again.

## Concepts
- cron health check
- scheduled job failures
- provider HTTP 429 rate limit
- connection error
- missed-fire catch-up

_Importance: 4 · Confidence: 1_
