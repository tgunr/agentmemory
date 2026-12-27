---
type: file_write
title: Created tests/test_server_browse.py with two browse_directory tests
description: Tests browse_directory listing and home default behavior
resource: agentmemory://observation/obs_mupuy186_e91e5a680d78
tags: ["async test", "monkeypatch", "directory browsing", "type checking", "file_write"]
timestamp: 2026-10-01T18:18:30.964230+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 4
confidence: 1
---
# Summary

A new test file was created with two async tests covering imgtagplus.server.browse_directory. The first checks that browsing a directory returns only child directories (excluding hidden dirs and files). The second checks that passing path=None defaults to the home directory and reports sandbox as False. Lint passed, but Pyright flags type mismatches because request and path are passed as None despite typed parameters.

## Facts
- File written: /Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_browse.py
- Test 1 verifies browse_directory lists only non-hidden directories and excludes files
- Test 2 verifies path=None defaults to home directory with sandbox=False
- Both tests monkeypatch _check_rate_limit to always return True
- Second test monkeypatches Path.home to tmp_path
- LSP reports type errors: request=None and path=None not assignable to Request[State] and str

## Concepts
- async test
- monkeypatch
- directory browsing
- type checking

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_browse.py`

_Importance: 4 · Confidence: 1_
