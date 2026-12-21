---
type: CommandRun
title: Gateway not running; stale gateway_state.json detected
description: Checked hermes gateway status and local health endpoints
resource: agentmemory://observation/obs_mxm0ba8i_d448266dd7f3
tags: ["Hermes gateway", "gateway status check", "stale state file", "ungraceful shutdown", "health endpoint", "服务健康检查", "commandrun"]
timestamp: 2026-12-13T15:36:49.554633+00:00
source: agentmemory
session_id: 20261213_093525_713bd6
importance: 5
confidence: 1
---
# Summary

The agent inspected the Hermes gateway status and probed two local health endpoints. The gateway is down and a stale state file indicates a previous ungraceful shutdown, so the recorded 'running' state is inaccurate. Health endpoints on ports 8787 and 8000 gave no response, confirming the service is unavailable.

## Facts
- `hermes gateway status` reports "✗ Gateway is not running"
- Warning: stale gateway_state.json records state 'running' but the recorded process is gone (likely ungraceful shutdown)
- Health checks on http://127.0.0.1:8787/health and http://127.0.0.1:8000/health returned empty responses
- Suggested remedies: `hermes gateway run` (foreground), `hermes gateway install` (user service), `sudo hermes gateway install --system` (boot-time service)
- Exit code 0; command ran in ~2.3s

## Concepts
- Hermes gateway
- gateway status check
- stale state file
- ungraceful shutdown
- health endpoint
- 服务健康检查

## Files
- `gateway_state.json`

_Importance: 5 · Confidence: 1_
