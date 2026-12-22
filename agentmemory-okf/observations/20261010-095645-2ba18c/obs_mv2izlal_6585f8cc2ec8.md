---
type: Search
title: Search for state/8000 rate limit references
description: Search of *.py in /Users/davec/.hermes/hermes-agent for patterns involving state and 8000
resource: agentmemory://observation/obs_mv2izlal_6585f8cc2ec8
tags: ["rate limit tracking", "token limits", "Python unit tests", "search"]
timestamp: 2026-10-10T15:04:48.518998+00:00
source: agentmemory
session_id: 20261010_095645_2ba18c
importance: 2
confidence: 1
---
# Summary

A search was run across Python files in the hermes-agent repository for rate limit state references involving 8000 or 8000 characters. The only hit was a token limit assertion in a rate limit tracker test, indicating the expected minimum token limit is 8,000,000 rather than 8000.

## Facts
- Search pattern: state.*8000|8000.*state|at most 8000|8000 characters
- Exactly 1 match returned in /Users/davec/.hermes/hermes-agent/tests/agent/test_rate_limit_tracker.py line 41
- Match content: assert state.tokens_min.limit == 8000000

## Concepts
- rate limit tracking
- token limits
- Python unit tests

## Files
- `/Users/davec/.hermes/hermes-agent/tests/agent/test_rate_limit_tracker.py`

_Importance: 2 · Confidence: 1_
