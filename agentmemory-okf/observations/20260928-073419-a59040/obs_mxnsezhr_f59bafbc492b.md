---
type: CommandRun
title: Hermes cron job failure investigation
description: Running cron diagnostics for job 4146a8cc1cca
resource: agentmemory://observation/obs_mxnsezhr_f59bafbc492b
tags: ["cron job failure", "module version mismatch", "mixed sys.modules", "hermes gateway restart", "GatewayRPCError", "RuntimeStoreError", "commandrun"]
timestamp: 2026-12-14T21:31:17.679048+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 6
confidence: 1
---
# Summary

The user attempted to run a specific hermes cron job to diagnose failures. The output reveals that recent code updates were not followed by a gateway restart, leading to module version mismatches and RPC/RuntimeStore errors.

## Facts
- Job 'Important-mail monitor' (4146a8cc1cca) failed during execution.
- Errors detected: GatewayRPCError: invalid_params and RuntimeStoreError: invalid_params.
- A previous `hermes update` caused a state mismatch where gateways are serving pre-update modules (mixed sys.modules).
- System suggests running `hermes update` or `hermes gateway restart` to resolve the inconsistency.

## Concepts
- cron job failure
- module version mismatch
- mixed sys.modules
- hermes gateway restart
- GatewayRPCError
- RuntimeStoreError

## Files
- `None`

_Importance: 6 · Confidence: 1_
