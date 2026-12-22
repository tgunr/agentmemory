---
type: FileRead
title: Persistent collector state unit tests
description: opportunity_scanner.state StateStore test suite
resource: agentmemory://observation/obs_mxw26umd_2e1288162fc6
tags: ["unit testing", "state persistence", "deduplication", "canonical URL", "file corruption handling", "opportunity_scanner.state", "fileread"]
timestamp: 2026-12-20T16:27:03.685718+00:00
source: agentmemory
session_id: local-21cd3f68ed6700e60c648f8421b5d843f1e4f6f72dbb1c19bb0b9b1bc24adc87
importance: 4
confidence: 1
---
# Summary

A tool returned Python unittest source for the opportunity_scanner.state module, defining behavioral contracts for persistent collector state. The suite validates deduplication, canonical URL normalization, time-window expiry, pruning, JSON save/load, file locking, corruption quarantine, and version mismatch handling using an injectable clock for deterministic timing.

## Facts
- Test module covers dedupe and run history for StateStore with STATE_VERSION import
- Tests verify URL canonical equivalence across query params, fragments, case, and trailing slash
- Window expiry tested at 29 days (still seen) and 31 days (not seen) using injectable Clock
- Prune removes entries older than window_days and returns count of pruned items
- Persistence roundtrip saves seen entries and run metadata including last_item_count to JSON
- Locked context manager auto-saves state on exit
- Corrupt JSON state is quarantined as state.json.corrupt-*, warnings contain "fresh", seen resets to empty
- Wrong state version (e.g., 99) is ignored on load

## Concepts
- unit testing
- state persistence
- deduplication
- canonical URL
- file corruption handling
- opportunity_scanner.state

_Importance: 4 · Confidence: 1_
