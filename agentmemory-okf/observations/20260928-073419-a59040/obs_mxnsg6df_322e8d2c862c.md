---
type: Search
title: Search for cron.submit pattern
description: Searching codebase for usage of the cron.submit method
resource: agentmemory://observation/obs_mxnsg6df_322e8d2c862c
tags: ["canonical method", "cron job submission", "FIFO queueing", "contract definition", "search"]
timestamp: 2026-12-14T21:32:13.251874+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 4
confidence: 1
---
# Summary

The search identified where the 'cron.submit' canonical method is defined and used. It revealed the contract structure in canonical.py and a corresponding test case in the cron test suite.

## Facts
- Found 125 matches for the pattern "cron.submit"
- Method is defined in tui_gateway/contracts/canonical.py
- CronSubmitResult includes session_id and admission_id
- canonical_method "cron.submit" uses CronRunParams and returns CronSubmitResult

## Concepts
- canonical method
- cron job submission
- FIFO queueing
- contract definition

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/canonical.py`
- `/Users/davec/.hermes/hermes-agent/tests/cron/test_canonical_receipt_bookkeeping.py`

_Importance: 4 · Confidence: 1_
