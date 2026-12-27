---
type: CommandRun
title: Listed active Hermes cron jobs
description: Filtered cron list output showed job IDs and names only
resource: agentmemory://observation/obs_mtbmqowo_e86e0a030156
tags: ["Hermes cron", "scheduled jobs", "commandrun"]
timestamp: 2026-08-27T14:40:22.678226+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 2
confidence: 0.9
---
# Summary

The terminal command queried Hermes cron jobs and filtered for IDs, names, and snapshot fields. It returned eight active jobs with their IDs and names, without showing provider or model snapshot details.

## Facts
- Command returned 8 active cron jobs: 6be6f050b670 Daily Unfinished-Session Audit; 9dfd463ca7d0 agentmemory-okf-mirror; 4b310d35c4fd hermes-conversations-okf-mirror; df2ba22a5941 nightly-okf-index; a9b330e497a5 Morning briefing; 4146a8cc1cca Important-mail monitor; 579965e2d62f Evening wind-down; d83aeb5238b5 Workday start reminder.
- No provider_snapshot or model_snapshot lines appeared in the filtered output.

## Concepts
- Hermes cron
- scheduled jobs

_Importance: 2 · Confidence: 0.9_
