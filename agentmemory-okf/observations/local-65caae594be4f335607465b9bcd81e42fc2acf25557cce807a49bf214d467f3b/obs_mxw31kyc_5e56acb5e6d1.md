---
type: file_edit
title: Updated dedup test in test_runner.py to cover item-memory loss scenario
description: tests/test_runner.py — idempotency/dedup regression test
resource: agentmemory://observation/obs_mxw31kyc_5e56acb5e6d1
tags: ["deduplication", "idempotency", "test regression", "state persistence", "file_edit"]
timestamp: 2026-12-20T16:50:57.492685+00:00
source: agentmemory
session_id: local-65caae594be4f335607465b9bcd81e42fc2acf25557cce807a49bf214d467f3b
importance: 5
confidence: 1
---
# Summary

A test patch extended the deduplication regression test. It now verifies that even when item memory is wiped but lead memory survives, the same leads are not reported twice (items reprocessed as new, zero new leads, at least one duplicate lead). This strengthens coverage of lead-level dedup independent of item state.

## Facts
- File edited: /home/davec/.hermes/kanban/workspaces/t_8742a3cd/base/tests/test_runner.py
- Removed assertion second.summary.leads_duplicate >= 1 from the second-run checks
- Added scenario: wipe state["items"] to {}, rerun as third, assert items_new == 2, leads_found == 0, leads_duplicate >= 1
- Added assertion that leads.jsonl and items.jsonl remain unchanged after the second run
- Retained assertion that second run report shows leads_found == 0

## Concepts
- deduplication
- idempotency
- test regression
- state persistence

## Files
- `/home/davec/.hermes/kanban/workspaces/t_8742a3cd/base/tests/test_runner.py`

_Importance: 5 · Confidence: 1_
