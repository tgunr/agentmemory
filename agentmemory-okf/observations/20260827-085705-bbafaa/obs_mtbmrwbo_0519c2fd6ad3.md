---
type: Error
title: Multiple Hermes cron jobs skipped due to inference config drift
description: Unpinned jobs fail closed after provider/model changed from nous/OpenRouter to local TurboQuant custom endpoint
resource: agentmemory://observation/obs_mtbmrwbo_0519c2fd6ad3
tags: ["cron drift skip", "inference config drift", "model pinning", "turboquant", "hermes cron", "error"]
timestamp: 2026-08-27T14:41:18.945313+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 6
confidence: 1
---
# Summary

Several scheduled Hermes cron jobs are failing closed because the global inference config drifted from the original pinned values (nous provider / tencent hy3:free) to a local TurboQuant custom endpoint. Each unpinned job is skipped to prevent unintended spend; restoring or explicitly pinning provider and model per job is required to resume runs.

## Facts
- 4 cron jobs affected: 9dfd463ca7d0, 4b310d35c4fd, df2ba22a5941, 579965e2d62f
- Drift: provider 'nous' -> 'custom'; model 'tencent/hy3:free' -> '/users/davec/mcp_local/turboquant-mlx-work/qwen3-8b-tq4'
- Each job has 3 consecutive failures with [drift_skip:silent] RuntimeError; no inference call made
- Jobs are unpinned; fix per job: hermes cron edit <id> --provider <provider> --model <model>
- Config file /Users/davec/.hermes/config.yaml has turboquant block present and 4 tq_switch.sh references
- Python can rewrite config directly (patch is guarded, shell is not)

## Concepts
- cron drift skip
- inference config drift
- model pinning
- turboquant
- hermes cron

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 6 · Confidence: 1_
