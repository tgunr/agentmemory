---
type: CommandRun
title: Cron list shows inference-config drift skips
description: Hermes scheduled jobs reported active cron entries, including three skipped jobs after global inference config changed.
resource: agentmemory://observation/obs_mtbmqhtf_b5c578263a1a
tags: ["Hermes cron scheduling", "inference config drift", "silent job skip", "job pinning", "OKF mirror index refresh", "commandrun"]
timestamp: 2026-08-27T14:40:13.488248+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 7
confidence: 1
---
# Summary

The cron listing revealed that most recent scheduled work is healthy except for three OKF/index mirror jobs that are silently skipped to prevent unintended spend after a global inference config change. The jobs remain unpinned, so they need explicit provider/model pinning or config restoration before they can run.

## Facts
- Command `hermes cron list` exited 0 and printed scheduled jobs; output was truncated by `head -60`.
- Job 6be6f050b670 Daily Unfinished-Session Audit runs at 0 2 * * *, next 2026-08-28T02:00:00-05:00, last run 2026-08-27T02:01:40 ok, using unfinished_session_audit.py in no-agent mode.
- Jobs 9dfd463ca7d0 agentmemory-okf-mirror, 4b310d35c4fd hermes-conversations-okf-mirror, and df2ba22a5941 nightly-okf-index failed with RuntimeError [drift_skip:silent] because the global inference config drifted from provider 'nous' to 'custom' and model 'tencent/hy3:free' to '/users/davec/mcp_local/turboquant-mlx-work/qwen3-8b-tq4'; they are unpinned and skipped without an inference call.
- Each drift-skip job has 3 failures in a row and stays skipped until pinned or restored; pinning can use `hermes cron edit` with explicit provider and model, and the alert references #44585.
- nightly-okf-index has schedule 17 3 * * * and skill kilo-agentmemory-integration; the other two drift jobs run at 0 3 * * * and next run 2026-08-28T03:00:00-05:00, while nightly-okf-index next run is 2026-08-28T03:17:00-05:00.
- Job a9b330e497a5 Morning briefing runs at 0 8 * * * and last run 2026-08-27T08:01:35 ok; job 4146a8cc1cca Important-mail monitor runs every 30 minutes and was active with next run 2026-08-27T10:00:00-05:00 before output truncation.

## Concepts
- Hermes cron scheduling
- inference config drift
- silent job skip
- job pinning
- OKF mirror index refresh

_Importance: 7 · Confidence: 1_
