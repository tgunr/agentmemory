---
type: Search
title: Worker lifecycle functions found in kanban_db_dispatch.py
description: search_files for def | lease | stale | reclaim | startup | boot
resource: agentmemory://observation/obs_muqjfxeq_a952c748ef7d
tags: ["worker reclamation", "stale task detection", "PID recycling", "boot_id", "heartbeat_worker", "crash/orphan detection", "dispatch_once", "search"]
timestamp: 2026-10-02T05:44:16.607342+00:00
source: agentmemory
session_id: 20261002_004400_0ab9d9
importance: 5
confidence: 1
---
# Summary

Search results reveal the worker lifecycle management layer in kanban_db_dispatch.py, covering stale/orphan detection, PID recycling guards using boot_id epochs, worker termination, reclaim deferral, and heartbeat monitoring. This is core infrastructure for the Kanban board's dispatch and respawn circuit breaker.

## Facts
- File: /Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py
- Dispatcher handles crash/stale/orphan detection, failure accounting, respawn circuit breaker, memory-aware concurrency caps, dispatch_once pass, worker spawning, log rotation, and run_daemon loop
- Reclaim-related functions: reap_worker_zombies (line 281), _pid_alive (line 311), _process_fingerprint (line 367), _worker_alive (line 381), _pid_recycled (line 396), _terminate_reclaimed_worker (line 443), reap_terminal_workers (line 504), _defer_reclaim_for_live_worker (line 577), heartbeat_worker (line 610)
- PID recycling protection uses gateway.drain_control.current_instantiation_epoch (boot_id + PID-1 start), which changes on every reboot/container recreate
- reclaim_deferred event recorded when a reclaimed worker survives termination, preventing duplicate spawn

## Concepts
- worker reclamation
- stale task detection
- PID recycling
- boot_id
- heartbeat_worker
- crash/orphan detection
- dispatch_once

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`

_Importance: 5 · Confidence: 1_
