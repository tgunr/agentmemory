---
type: CommandRun
title: Inspect concurrency limiter and terminal run statuses
description: grep in gateway/platforms api_server.py and api_server_runs.py
resource: agentmemory://observation/obs_mxub6von_9b7a40c03524
tags: ["concurrency limiting", "rate limiting 429", "terminal run status", "idempotency", "commandrun"]
timestamp: 2026-12-19T11:03:29.255949+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 4
confidence: 1
---
# Summary

Explored the API server's concurrency-limiting logic and run lifecycle terminal statuses. The concurrency gate returns a 429 rate-limit error when inflight runs reach the configured max, excluding the current request's own reservation. Run terminal states are completed/failed/cancelled, used for shutdown and idempotency handling.

## Facts
- _concurrency_limited_response in api_server.py returns 429 when active_agent_work_count() >= _max_concurrent_runs (0 disables)
- Current request's reservation is subtracted from inflight count so it doesn't consume its own last slot
- TERMINAL_STATUSES imported from api_server_run_idempotency into api_server_runs.py
- Run statuses include completed, failed, cancelled; cancelled used when interrupted
- Shutdown handling checks status not in TERMINAL_STATUSES and rewrites cancellations accordingly

## Concepts
- concurrency limiting
- rate limiting 429
- terminal run status
- idempotency

## Files
- `gateway/platforms/api_server.py`
- `gateway/platforms/api_server_runs.py`

_Importance: 4 · Confidence: 1_
