---
type: file_edit
title: Update test for missing file with missing folder
description: Fixing expected HTTP status code and body assertion in reveal-helper tests
resource: agentmemory://observation/obs_mxqikohi_4e4c2338cc01
tags: ["unit testing", "HTTP status codes", "error handling", "Python testing", "file_edit"]
timestamp: 2026-12-16T19:19:05.718161+00:00
source: agentmemory
session_id: local-1929406720fe077e3d538f79335f3f072ad07790752cd17662d067307bc51b62
importance: 4
confidence: 1
---
# Summary

The test was incorrectly expecting a 400 error for a file within the root but inside a non-existent directory. The test was updated to correctly expect a 404 status and verify the error response structure.

## Facts
- Changed expected HTTP status code from 400 to 404 for missing directory paths.
- Added assertion to verify body contains {"status": "missing"}.
- Added assertion to verify open_calls() is empty.

## Concepts
- unit testing
- HTTP status codes
- error handling
- Python testing

## Files
- `/Volumes/alpha/sites/cc/tests/selection/reveal-helper.test.py`

_Importance: 4 · Confidence: 1_
