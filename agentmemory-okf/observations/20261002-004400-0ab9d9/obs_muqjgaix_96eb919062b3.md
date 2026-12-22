---
type: FileRead
title: read release_stale_claims in kanban_db.py
description: Lines 2415–2476 of kanban_db.py (truncated)
resource: agentmemory://observation/obs_muqjgaix_96eb919062b3
tags: ["task claim expiration and reclamation", "worker heartbeat liveness", "kanban_db.py", "release_stale_claims", "fileread"]
timestamp: 2026-10-02T05:44:33.606941+00:00
source: agentmemory
session_id: 20261002_004400_0ab9d9
importance: 6
confidence: 1
---
# Summary

Read the release_stale_claims function from kanban_db.py, which handles reclaiming expired task claims. The function distinguishes between live host-local workers (extends their claim) and stale/expired claims (reclaims and optionally terminates the worker), with a heartbeat-staleness backstop to catch wedged workers whose PID is still alive but making no progress.

## Facts
- Function release_stale_claims(conn, signal_fn=None, failure_limit=None) -> int reclaims running tasks where claim_expires < now
- Each reclaim books a non-success attempt via _record_task_failure (#111306) so consecutive_failures doesn't stay at 0
- Host-local workers with an alive PID and fresh heartbeat get their claim extended instead of reclaimed
- Backstop: if last_heartbeat_at is older than DEFAULT_CLAIM_HEARTBEAT_MAX_STALE_SECONDS (1h), reclaim even if PID is alive (catches wedged logic-loop workers)
- _touch_activity (run_agent.py) bridges chunk-level liveness into last_heartbeat_at via #31752
- enforce_max_runtime and detect_crashed_workers remain upper bounds for genuinely wedged or dead workers

## Concepts
- task claim expiration and reclamation
- worker heartbeat liveness
- kanban_db.py
- release_stale_claims

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db.py`

_Importance: 6 · Confidence: 1_
