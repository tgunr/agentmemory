---
type: CommandRun
title: Hermes kanban configuration retrieved via CLI
description: Executed hermes config get kanban --json to inspect settings
resource: agentmemory://observation/obs_muqieh1b_a74c7292945d
tags: ["Hermes CLI configuration", "kanban settings", "dispatch profiles and reconciliation", "commandrun"]
timestamp: 2026-10-02T05:15:09.116916+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 4
confidence: 1
---
# Summary

Ran the Hermes CLI to fetch kanban configuration in JSON format. The command succeeded and returned settings governing auto-subscription, dispatch intervals, failure limits, worker log rotation, decomposition, orphan reconciliation, and retention. This reveals the current kanban operational parameters for the Hermes system.

## Facts
- Command: cd ~ && hermes config get kanban --json 2>&1 | head -20
- Exit code: 0, no errors
- auto_subscribe_on_create: true
- dispatch_interval_seconds: 60
- failure_limit: 2
- worker_log_rotate_bytes: 2097152
- worker_log_backup_count: 1
- auto_decompose: true, auto_decompose_per_tick: 3
- reconcile_orphans: true, done_sub_retention_days: 30
- dispatch_stale_timeout_seconds: 14400

## Concepts
- Hermes CLI configuration
- kanban settings
- dispatch profiles and reconciliation

## Files
- `~`

_Importance: 4 · Confidence: 1_
