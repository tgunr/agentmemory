---
type: file_edit
title: Added start_submission method to ledger.py
description: Applied patch to amazon_access/ledger.py inserting atomic submission logic after begin_attempt
resource: agentmemory://observation/obs_mxuepkqf_841e3527e4d4
tags: ["atomic transaction pattern", "idempotency / duplicate order prevention", "nonce burn / TokenReused", "ledger state mutation", "file_edit"]
timestamp: 2026-12-19T12:42:00.375244+00:00
source: agentmemory
session_id: local-cbb07d8fd30f406d1e30500765c44ce2eb3f4119dd3837685186e8125ade9fe5
importance: 6
confidence: 1
---
# Summary

A patch inserted the start_submission method into ledger.py, extending the ledger with an atomic transaction that checks for recent duplicate orders, rejects reused nonces, burns the nonce, and records a pending attempt—all within one _mutate call to prevent inconsistent state from crashes or exceptions.

## Facts
- File patched: /home/davec/.hermes/kanban/workspaces/t_f40bd249/amazon-access/src/amazon_access/ledger.py
- New method start_submission(summary_hash, nonce) added, wrapping duplicate checks, nonce burn, and attempt creation in a single _mutate(apply) transaction
- Raises DuplicateOrder if an order for the same summary was placed within DUPLICATE_WINDOW (24h) or if a previous attempt exists
- Raises TokenReused if the nonce already appears in data["used_nonces"]
- Records the nonce as used and creates a pending attempt atomically so a crash cannot leave a consumed nonce without the in-flight marker
- Patch succeeded (status ok, duration 153ms, no error); task_id c4e37d0a-851b-49ec-afc9-c31973de716a

## Concepts
- atomic transaction pattern
- idempotency / duplicate order prevention
- nonce burn / TokenReused
- ledger state mutation

## Files
- `/home/davec/.hermes/kanban/workspaces/t_f40bd249/amazon-access/src/amazon_access/ledger.py`

_Importance: 6 · Confidence: 1_
