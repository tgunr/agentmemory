---
type: CommandRun
title: Searched tests for monkeypatch and patch.dict usage
description: Ran grep in /Users/davec/Work/freefall/tests/*.py for MonkeyPatch, patch.dict, and session-scoped fixtures
resource: agentmemory://observation/obs_mxw1xf56_e287653a2cd7
tags: ["mock patching", "pytest monkeypatch", "unittest.mock.patch.dict", "test environment mocking", "commandrun"]
timestamp: 2026-12-20T16:19:43.722180+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 3
confidence: 1
---
# Summary

A terminal grep command was executed in the freefall repository to locate monkey patching and environment variable mocking patterns in test files. Two usages of unittest.mock.patch.dict were found in tests/test_openai_adapters.py, both mocking os.environ for OpenAI adapter tests. This helps identify how tests isolate external dependencies and configure base URLs.

## Facts
- Command searched tests/*.py for patterns: MonkeyPatch(), patch.dict, scope="session", scope='session'
- Found 2 matches in tests/test_openai_adapters.py at lines 125 and 252
- Line 125: with patch.dict("os.environ", {"FREEFALL_NEMOTRON_BASE_URL": "http://127.0.0.1:18004/v1"})
- Line 252: with patch.dict("os.environ", {}, clear=True), patch("httpx.AsyncClient") as client:
- Command exit code was 0, duration 136ms, no errors

## Concepts
- mock patching
- pytest monkeypatch
- unittest.mock.patch.dict
- test environment mocking

## Files
- `tests/test_openai_adapters.py`

_Importance: 3 · Confidence: 1_
