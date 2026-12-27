---
type: CommandRun
title: Hermes cron list shows failing scheduled jobs
description: Four active jobs reported inference-config drift or context-window failures
resource: agentmemory://observation/obs_mtln2p6h_e7cb71bf96c2
tags: ["cron scheduling", "inference config drift", "context window minimum", "Hermes Agent", "commandrun"]
timestamp: 2026-09-03T14:47:24.663073+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 6
confidence: 1
---
# Summary

The cron listing shows all four visible active jobs currently failing. Three jobs are skipped due to unpinned global inference config drift, while the evening job fails because its configured model's context window is below Hermes' required minimum.

## Facts
- Command `hermes cron list` exited 0
- Job a9b330e497a5 runs daily at 08:00 with skill google-workspace and had 4 consecutive drift-skip failures
- Job 4146a8cc1cca "Important-mail monitor" runs every 30 minutes with skill email-inbox-triage and had 190 consecutive drift-skip failures
- Job 579965e2d62f "Evening wind-down" runs daily at 21:00 and failed because qwen3:14b has a 40,960-token context window below Hermes' 64,000 minimum
- Job d83aeb5238b5 "Workday start reminder" runs weekdays at 09:00 and had 4 consecutive drift-skip failures
- Drift-skip errors cite provider change from 'nous' to 'kilocode' and model change from 'tencent/hy3:free' to 'kilo-auto/efficient' on unpinned jobs

## Concepts
- cron scheduling
- inference config drift
- context window minimum
- Hermes Agent

_Importance: 6 · Confidence: 1_
