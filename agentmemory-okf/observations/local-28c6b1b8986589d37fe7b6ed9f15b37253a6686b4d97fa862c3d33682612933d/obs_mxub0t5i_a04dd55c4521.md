---
type: CommandRun
title: Viewed idempotency and concurrency logic in api_server_runs.py
description: Lines 820-900 of gateway platform run handler
resource: agentmemory://observation/obs_mxub0t5i_a04dd55c4521
tags: ["idempotency key validation", "concurrency limiting", "session routing precedence", "API server runs", "commandrun"]
timestamp: 2026-12-19T10:58:46.038191+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 4
confidence: 1
---
# Summary

Read lines 820-900 of api_server_runs.py to inspect the run creation flow. The excerpt shows idempotency key validation, idempotency store lookup for conflict/reused outcomes, concurrency slot reservation, run_id assignment, and session resolution precedence. This is read-only reconnaissance of existing API server run handling logic.

## Facts
- Tool: terminal, command: sed -n '820,900p' gateway/platforms/api_server_runs.py in ~/.hermes/hermes-agent
- Status: ok, duration 107ms, no error
- Idempotency-Key validated as 1-255 visible ASCII characters; invalid keys return 400 invalid_idempotency_key
- Code path includes idempotency lookup (conflict/reused replay), concurrency limit enforcement, run_id generation, and session_id precedence (body > chain > header)

## Concepts
- idempotency key validation
- concurrency limiting
- session routing precedence
- API server runs

## Files
- `~/.hermes/hermes-agent/gateway/platforms/api_server_runs.py`

_Importance: 4 · Confidence: 1_
