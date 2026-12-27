---
type: Search
title: Found state compaction constants and fit_state function
description: Searched Python files for max_state_tokens and fit_state definitions
resource: agentmemory://observation/obs_mv2iwjza_37357c7efcc8
tags: ["state compaction", "token budgeting", "max_state_tokens", "fit_state function", "search"]
timestamp: 2026-10-10T15:02:26.850354+00:00
source: agentmemory
session_id: 20261010_095645_2ba18c
importance: 5
confidence: 1
---
# Summary

A file search located the state compaction logic in jev_arm.py, revealing the max_state_tokens default of 25,000 and the fit_state function that enforces token budgets by truncating history and raising an error if the limit is still exceeded. This defines the core state size constraint for the Hermes agent evaluation framework.

## Facts
- File /Users/davec/.hermes/hermes-agent/evals/compaction/jev_arm.py contains 4 matches for state limit patterns
- Default max_state_tokens is 25_000 at line 112
- fit_state function defined at line 222, takes messages, calls, and JevOptions
- Line 245 compares tokens against opt.max_state_tokens to decide fit
- Line 326 raises ValueError when history exceeds limit after truncation

## Concepts
- state compaction
- token budgeting
- max_state_tokens
- fit_state function

## Files
- `/Users/davec/.hermes/hermes-agent/evals/compaction/jev_arm.py`

_Importance: 5 · Confidence: 1_
