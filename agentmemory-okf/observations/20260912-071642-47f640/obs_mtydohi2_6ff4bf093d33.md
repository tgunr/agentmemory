---
type: CommandRun
title: Query session_turn_leases for live vs expired turn leases
description: Diagnostic check of ~/.hermes/state.db turn-lease table
resource: agentmemory://observation/obs_mtydohi2_6ff4bf093d33
tags: ["session turn lease", "SQLite diagnostic query", "lease expiration", "commandrun"]
timestamp: 2026-09-12T12:45:25.266878+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 3
confidence: 1
---
# Summary

A diagnostic SQLite query listed the 10 most recent session_turn_leases with computed live status. Only one lease remains live (conversation 20260912_071642_47f640 held by pid 78956, expiring 07:49:33), while all others have expired, indicating normal lease churn with one active turn in progress.

## Facts
- Database: ~/.hermes/state.db, table session_turn_leases
- One live (non-expired) lease: conversation_id 20260912_071642_47f640, holder pid=78956, acquired 2026-09-12 07:43:33, expires 2026-09-12 07:49:33
- Current epoch 1789217125 = 2026-09-12 07:45:25 local; live lease has ~4 min remaining
- Remaining 9 leases shown are expired (live=0), spanning 2026-08-15 to 2026-09-03
- Expired holders span platforms cli, desktop, tui across multiple pids
- Query limited to 10 rows ordered by acquired_at DESC

## Concepts
- session turn lease
- SQLite diagnostic query
- lease expiration

## Files
- `~/.hermes/state.db`

_Importance: 3 · Confidence: 1_
