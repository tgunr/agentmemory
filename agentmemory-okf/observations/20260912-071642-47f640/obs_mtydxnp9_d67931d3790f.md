---
type: FileRead
title: Read active-session lease acquisition, release, and transfer logic
description: Reading /Users/davec/.hermes/hermes-agent/hermes_cli/active_sessions.py lines 501-578
resource: agentmemory://observation/obs_mtydxnp9_d67931d3790f
tags: ["active session lease", "file locking", "process liveness", "session ownership", "HERMES_HOME profile override", "Python", "fileread"]
timestamp: 2026-09-12T12:52:33.209413+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 2
confidence: 1
---
# Summary

The read covers active-session lease management in hermes_cli/active_sessions.py: ownership-aware acquisition with re-entrancy and capacity limits, idempotent release, and transfer that preserves the slot. These details matter for correct multi-session registry behavior and avoiding stale or incorrectly fenced leases.

## Facts
- Lines 501-526 cover active-session lease acquisition: an existing entry is updated in place when _is_same_writer(existing, metadata) is true, rewriting the state file and returning the lease without a conflict.
- If the existing lease belongs to a different writer, acquisition refuses with SESSION_NOT_OWNED and a message including the session key, existing pid, and surface.
- Capacity is checked second and only when max_sessions is not None; if the entry count meets or exceeds max_sessions it refuses with MAX_CONCURRENT_SESSIONS and a message with active count, max, and surface. Otherwise the new entry is appended and the state file is written.
- release_active_session releases through the lease's original registry paths, preferring that registry when a profile HERMES_HOME override may apply (see #85431); it uses _FileLock, treats already-released leases as no-ops, reads live entries with liveness tracking, drops the lease id, and marks lease.released.
- transfer_active_session moves an existing lease to a new session id without dropping the slot; it returns False for an empty id or an already released lease, and for disabled leases it only updates lease.session_id and returns True.
- For enabled leases under _FileLock, transfer never resurrects a durably removed lease after a release race, refuses when the registry is unavailable, updates the matching lease_id entry with new session_id and updated_at plus optional cleaned metadata, and appends an entry when missing while tracking liveness; the returned output was truncated after this point.

## Concepts
- active session lease
- file locking
- process liveness
- session ownership
- HERMES_HOME profile override
- Python

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/active_sessions.py`

_Importance: 2 · Confidence: 1_
