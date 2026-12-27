---
type: CommandRun
title: Pytest run shows auth header leaking to local Ollama
description: Terminal command tailed pytest log after killing test process
resource: agentmemory://observation/obs_mxw1l8ku_57dc6b059465
tags: ["pytest", "authorization header", "Ollama API", "test failure", "providers", "commandrun"]
timestamp: 2026-12-20T16:10:15.342117+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 6
confidence: 1
---
# Summary

A terminal command was run to interrupt a test process and inspect the pytest log. The output reveals two test failures in the providers test suite where authorization headers are being sent to local Ollama endpoints (localhost:11434), violating the expectation that local requests carry no auth header. This indicates a bug in provider header handling where auth leaks to non-remote/Local model calls.

## Facts
- Command: kill -INT 81929; sleep 5; tail -40 /tmp/ff-pytest-after.log | cut -c1-220
- Test file tests/test_providers.py::test_openrouter_and_compatible FAILED
- Test file tests/test_providers_plus.py::test_ollama_turns_thinking_off_by_default FAILED
- Both failures assert 'authorization' not in headers for requests to localhost:11434 (Ollama)
- Ollama requests incorrectly include an Authorization header when they should not
- test_ollama_turns_thinking_off_by_default also checks reasoning_effort == "none" and think is False for ollama:qwen3-vl:8b
- pytest exit code 2 with KeyboardInterrupt after test failures
- Log source: /tmp/ff-pytest-after.log

## Concepts
- pytest
- authorization header
- Ollama API
- test failure
- providers

## Files
- `tests/test_providers.py`
- `tests/test_providers_plus.py`
- `/tmp/ff-pytest-after.log`

_Importance: 6 · Confidence: 1_
