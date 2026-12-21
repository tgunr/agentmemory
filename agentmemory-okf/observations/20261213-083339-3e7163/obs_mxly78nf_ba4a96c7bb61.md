---
type: Search
title: Search finds gateway lock and PID liveness functions in status.py
description: hermes-agent gateway status module lock management
resource: agentmemory://observation/obs_mxly78nf_ba4a96c7bb61
tags: ["gateway runtime lock", "PID-reuse guard", "process liveness check", "file locking", "search"]
timestamp: 2026-12-13T14:37:41.643383+00:00
source: agentmemory
session_id: 20261213_083339_3e7163
importance: 4
confidence: 1
---
# Summary

A file search in the hermes-agent gateway module located key functions for runtime lock management and PID liveness verification in status.py. The results show _read_gateway_lock_record reads lock metadata, _live_pid_from_record validates a recorded PID against a start-time PID-reuse guard, and _is_gateway_runtime_lock_active_strict probes lock file ownership while treating access errors as problems rather than absence. This surfaces the core mechanism the gateway uses to detect whether another runtime instance holds an active lock.

## Facts
- search_files queried /Users/davec/.hermes/hermes-agent/gateway/status.py for def _is_gateway_runtime_lock_active_strict, def _live_pid_from_record, and def _read_gateway_lock_record
- Matches located _read_gateway_lock_record at line 872, _live_pid_from_record at line 888, and _is_gateway_runtime_lock_active_strict at line 1042
- _live_pid_from_record validates a recorded PID against _pid_exists and a start-time PID-reuse guard via _start_times_conflict
- _is_gateway_runtime_lock_active_strict opens the lock path r+ and treats OSError access failures as inspectability errors, not absence
- Search status ok, duration 71ms, total_count 50, task_id 20261213_083339_3e7163

## Concepts
- gateway runtime lock
- PID-reuse guard
- process liveness check
- file locking

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/status.py`

_Importance: 4 · Confidence: 1_
