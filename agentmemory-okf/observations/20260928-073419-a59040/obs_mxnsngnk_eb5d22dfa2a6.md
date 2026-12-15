---
type: CommandRun
title: Inspect Hermes cron runs and gateway logs
description: Debugging cron job failures and gateway state
resource: agentmemory://observation/obs_mxnsngnk_eb5d22dfa2a6
tags: ["mixed sys.modules", "GatewayRPCError", "RuntimeStoreError", "absolute path validation", "hermes cron runs", "commandrun"]
timestamp: 2026-12-14T21:37:53.168837+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 6
confidence: 1
---
# Summary

The command inspected recent cron runs and gateway logs to diagnose failures. It revealed a system inconsistency requiring a gateway restart and identified a specific validation error where `cwd` was not an absolute path, causing cron submissions to be refused.

## Facts
- A previous `hermes update` left gateways in an inconsistent state (mixed sys.modules).
- Cron job 4146a8cc1cca had two failures: GatewayRPCError (invalid_params) and RuntimeStoreError (invalid_params).
- Gateway log shows `cron.submit refused` for profile `default` due to `invalid_params`: `cwd` must be an absolute path.
- `TELEGRAM_BOT_TOKEN` is missing for the kanban-empowered coordinator profile.

## Concepts
- mixed sys.modules
- GatewayRPCError
- RuntimeStoreError
- absolute path validation
- hermes cron runs

## Files
- `~/.hermes/logs/gateway.log`

_Importance: 6 · Confidence: 1_
