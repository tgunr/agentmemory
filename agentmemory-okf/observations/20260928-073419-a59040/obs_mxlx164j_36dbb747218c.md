---
type: CommandRun
title: Hermes cron status reveals GPU price monitor job and Gateway error
description: Terminal command queried cron runs and filtered price-related scheduled jobs
resource: agentmemory://observation/obs_mxlx164j_36dbb747218c
tags: ["Hermes cron", "GPU price monitor", "GatewayUnavailableError", "scheduled job", "commandrun"]
timestamp: 2026-12-13T14:04:58.819608+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 5
confidence: 1
---
# Summary

The terminal command inspected Hermes cron execution history for job e383dfd59601 and listed price-related scheduled jobs. It surfaced a GatewayUnavailableError caused by service_manager_unavailable on one failed run, while confirming the GPU price monitor cron job remains active with daily 08:00 execution, email and telegram delivery, and a currently running execution instance.

## Facts
- Command: hermes cron runs e383dfd59601 --limit 5; echo ---; hermes cron list | grep -A12 -i "price"
- Exit code 0, status ok, duration 1892ms
- Failed job b366bd0018f146d6ad7164676d4cbbfb reported GatewayUnavailableError: service_manager_unavailable
- Cron job "GPU price monitor" scheduled 0 8 * * *, repeats infinitely, next run 2026-12-14T08:00:00-06:00
- Script gpu_price_monitor.sh runs in no-agent mode, delivers via email and telegram
- Last run succeeded 2026-12-13T07:15:42.255005-06:00; current execution ce8460bc54984e669cfe875329c598e0 is running

## Concepts
- Hermes cron
- GPU price monitor
- GatewayUnavailableError
- scheduled job

## Files
- `gpu_price_monitor.sh`

_Importance: 5 · Confidence: 1_
