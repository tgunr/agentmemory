---
type: CommandRun
title: Python unittest suite fails 4 of 66 tests in test_reddit.py
description: Ran in kanban workspace t_c9a13b5c via terminal
resource: agentmemory://observation/obs_mxw25zaw_1d0a88f4bfdf
tags: ["Python unittest", "HTTP 429 rate limit retry backoff", "test_reddit.py", "commandrun"]
timestamp: 2026-12-20T16:26:23.096261+00:00
source: agentmemory
session_id: local-0362aa14a05beb2bd39dcd2cf062472dcf67ec92db1e124bae806ffdbfa4b09e
importance: 5
confidence: 1
---
# Summary

A unittest discovery run over 66 tests in the kanban workspace produced 4 failures in test_reddit.py, all related to HTTP rate-limit sleep/backoff behavior. The pipeline exit code was 0 because tail masked the real unittest exit status; the command should be re-run without piping to confirm true failure status.

## Facts
- Command: python3 -m unittest discover -s tests -v (duration 1361ms, exit_code 0 via tail pipe)
- 66 tests ran, 4 failures
- test_rate_limit_headers_cause_sleep: expected sleeps [12.0], got []
- test_retries_429_then_succeeds: expected sleeps [7.0], got [1.0]
- Exit code 0 is from tail/pipe, not unittest; run must be treated as FAILED
- Working directory: /home/davec/.hermes/kanban/workspaces/t_c9a13b5c

## Concepts
- Python unittest
- HTTP 429 rate limit retry backoff
- test_reddit.py

## Files
- `/home/davec/.hermes/kanban/workspaces/t_c9a13b5c/tests/test_reddit.py`

_Importance: 5 · Confidence: 1_
