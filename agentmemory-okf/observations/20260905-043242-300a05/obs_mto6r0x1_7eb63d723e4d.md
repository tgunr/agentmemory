---
type: CommandRun
title: Inspected Hermes SQLite state database tables
description: Post-tool query of ~/.hermes/profiles/default/state.db
resource: agentmemory://observation/obs_mto6r0x1_7eb63d723e4d
tags: ["SQLite", "Hermes state database", "schema inspection", "session pruning", "compression finalization", "commandrun"]
timestamp: 2026-09-05T09:33:44.674712+00:00
source: agentmemory
session_id: 20260905_043242_300a05
importance: 2
confidence: 1
---
# Summary

A terminal tool call inspected the Hermes profile SQLite database to check table sizes and metadata. The state metadata contains two flag-like rows, while the routing and hygiene tables are empty, which may be relevant to diagnosing session pruning or compression finalization state.

## Facts
- A Python sqlite3 script queried ~/.hermes/profiles/default/state.db and printed row counts plus up to 5 rows per table.
- state_meta contained 2 rows: ('ghost_session_prune_v1', '1') and ('orphaned_compression_finalize_v1', '1').
- gateway_routing contained 0 rows.
- gateway_hygiene_state contained 0 rows.
- The command exited with code 0 and no error output.

## Concepts
- SQLite
- Hermes state database
- schema inspection
- session pruning
- compression finalization

## Files
- `~/.hermes/profiles/default/state.db`

_Importance: 2 · Confidence: 1_
