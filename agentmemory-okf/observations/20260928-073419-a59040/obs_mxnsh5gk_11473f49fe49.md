---
type: CommandRun
title: List active Hermes cron jobs
description: Inspecting scheduled tasks and system health via hermes cron
resource: agentmemory://observation/obs_mxnsh5gk_11473f49fe49
tags: ["cron jobs", "gateway restart", "module mismatch", "sys.modules", "hermes update", "commandrun"]
timestamp: 2026-12-14T21:32:58.724741+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 5
confidence: 1
---
# Summary

The user executed a filtered list of active hermes cron jobs. The output reveals a warning that the system is in a potentially inconsistent state because gateways were not restarted after a code update, which could lead to module mismatch issues.

## Facts
- A previous `hermes update` was performed but gateways were not restarted.
- Gateways may be serving outdated modules due to mixed sys.modules state.
- Multiple active cron jobs are scheduled with various next-run times.
- Recommended fix: run `hermes update` or `hermes gateway restart`.

## Concepts
- cron jobs
- gateway restart
- module mismatch
- sys.modules
- hermes update

_Importance: 5 · Confidence: 1_
