---
type: CommandRun
title: Inspect Hermes agent timeout/restart config values
description: Query current config and locate restart_drain_timeout in ~/.hermes/config.yaml
resource: agentmemory://observation/obs_mxyfc3oz_705b89a043ed
tags: ["Hermes config", "timeout settings", "restart drain", "commandrun"]
timestamp: 2026-12-22T08:10:36.083022+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 2
confidence: 1
---
# Summary

Inspected Hermes agent configuration for restart/drain/timeout settings. Values include a 180-second restart drain timeout and 1800-second gateway/restart-after-turn timeouts. No errors occurred.

## Facts
- gateway_timeout: 1800; gateway_turn_lease_timeout: 5; restart_drain_timeout: 180; cron_drain_timeout: 30
- restart_after_turn_timeout: 1800; build_wait_timeout: 600; stream_drain_timeout: 2.0; gateway_timeout_warning: 900
- clarify_timeout: 600; session_stall_timeout: 300; gateway_startup_restore_drain_timeout: 30; gateway_startup_warmup_timeout: 20
- local_stream_stale_timeout: 900; timeout_s: 600.0
- ~/.hermes/config.yaml line 25 sets restart_drain_timeout: 180

## Concepts
- Hermes config
- timeout settings
- restart drain

## Files
- `~/.hermes/config.yaml`

_Importance: 2 · Confidence: 1_
