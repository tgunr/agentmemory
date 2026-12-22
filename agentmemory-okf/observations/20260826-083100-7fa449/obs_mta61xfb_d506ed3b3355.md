---
type: CommandRun
title: Switched TurboQuant to /tq14; health check failed
description: Ran tq_switch.sh 14 to load qwen3-14b-tq4 on port 8000; :8080 endpoints unreachable
resource: agentmemory://observation/obs_mta61xfb_d506ed3b3355
tags: ["model serving / LLM inference endpoint", "tq_switch.sh", "health check", "commandrun"]
timestamp: 2026-08-26T14:05:27.284866+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 5
confidence: 1
---
# Summary

The agent switched the TurboQuant inference service to version 14 using the tq_switch.sh script, which started qwen3-14b-tq4 on port 8000. Verification curls to localhost:8080 for /health and /v1/models both failed, indicating the service may not be exposing endpoints on that port or is not yet ready.

## Facts
- Executed: bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh 14
- Result: TurboQuant 14 up on :8000 (/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4)
- Health check curl -s http://localhost:8080/health returned: health endpoint not available
- Models check curl -s http://localhost:8080/v1/models returned no data (failed)
- Exit code: 0, no error reported

## Concepts
- model serving / LLM inference endpoint
- tq_switch.sh
- health check

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4`

_Importance: 5 · Confidence: 1_
