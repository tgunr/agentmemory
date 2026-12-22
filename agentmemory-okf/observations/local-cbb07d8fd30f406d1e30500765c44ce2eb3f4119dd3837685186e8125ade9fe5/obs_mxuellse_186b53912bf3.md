---
type: FileRead
title: Idempotency ledger module for preventing duplicate orders
description: Python Ledger class with JSON persistence, file lock, and atomic replace
resource: agentmemory://observation/obs_mxuellse_186b53912bf3
tags: ["idempotency ledger", "file locking", "atomic file writes", "JSON persistence", "Decimal monetary values", "dataclasses", "fileread"]
timestamp: 2026-12-19T12:38:55.118206+00:00
source: agentmemory
session_id: local-cbb07d8fd30f406d1e30500765c44ce2eb3f4119dd3837685186e8125ade9fe5
importance: 7
confidence: 1
---
# Summary

The tool returned the source of a Python idempotency ledger that tracks previews, used nonces, in-flight attempts, and placed orders so retries after a crash cannot double-order. The attempt is recorded before the final click and the summary hash is refused for 24 hours after a successful placement, per GR-07, FM-15, and FM-17.

## Facts
- Ledger is file-backed and guarded by exclusive_lock on a lock path defaulting to the ledger path plus .lock.
- Writes use a temp file with json.dump(sort_keys=True, indent=2), fsync, chmod 0o600, then os.replace for atomic replacement.
- Constants: SCHEMA_VERSION=1, DUPLICATE_WINDOW=24 hours, PREVIEW_TTL=15 minutes, RETENTION=30 days.
- OrderRecord holds summary_hash, order_id, total as Decimal, and placed_at; Attempt holds summary_hash, state pending or unknown, started_at, and optional note.
- Ledger accepts an injectable clock (default utcnow) and raises RuntimeError on unsupported schema version.
- Imports DuplicateOrder and TokenReused from .errors and uses exclusive_lock from .locks.

## Concepts
- idempotency ledger
- file locking
- atomic file writes
- JSON persistence
- Decimal monetary values
- dataclasses

_Importance: 7 · Confidence: 1_
