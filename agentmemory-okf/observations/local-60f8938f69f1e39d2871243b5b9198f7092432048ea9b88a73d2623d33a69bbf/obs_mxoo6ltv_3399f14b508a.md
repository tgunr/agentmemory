---
type: CommandRun
title: Run unit tests for reveal_in_finder
description: Executing unittest for test_reveal_in_finder.py
resource: agentmemory://observation/obs_mxoo6ltv_3399f14b508a
tags: ["unit testing", "Python unittest", "error handling", "assertion error", "commandrun"]
timestamp: 2026-12-15T12:20:34.435672+00:00
source: agentmemory
session_id: local-60f8938f69f1e39d2871243b5b9198f7092432048ea9b88a73d2623d33a69bbf
importance: 5
confidence: 1
---
# Summary

The user ran the unittest suite for the reveal_in_finder module. The test suite failed on a single test case where the status code returned for a malformed ID was 'missing' instead of the expected 'invalid'.

## Facts
- Ran 30 tests in 0.896s
- One failure detected: test_malformed_id_refused
- AssertionError: 'missing' != 'invalid' in test_reveal_in_finder.py at line 125
- The failure is due to an unexpected status 'missing' instead of 'invalid' when encountering an 'onlyonepart' malformed ID

## Concepts
- unit testing
- Python unittest
- error handling
- assertion error

## Files
- `test_reveal_in_finder.py`

_Importance: 5 · Confidence: 1_
