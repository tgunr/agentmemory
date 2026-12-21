---
type: CommandRun
title: Verify OLLAMA_API_KEY absent during pytest run
description: Ran pytest with envstart plugin and plain python check
resource: agentmemory://observation/obs_mxw1xabc_ce5e2823a973
tags: ["pytest plugin", "environment variable", "OLLAMA_API_KEY", "pytest_sessionstart", "commandrun"]
timestamp: 2026-12-20T16:19:37.464356+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 4
confidence: 1
---
# Summary

A terminal command verified that OLLAMA_API_KEY is not present in the environment both during a pytest session (via a envstart plugin hook) and in a plain Python interpreter. The envstart.py hook printed "START OLLAMA_API_KEY set: False value len 0" and all tests passed, confirming the key is absent.

## Facts
- Created /Users/davec/.hermes/profiles/develop/cache/scratch/envstart.py with pytest_sessionstart hook printing OLLAMA_API_KEY presence
- Ran pytest -q -p no:cacheprovider -p envstart -s -x tests/test_providers.py with PYTHONPATH set to scratch dir
- pytest output: START OLLAMA_API_KEY set: False value len 0, all tests passed (dots)
- Plain python check: OLLAMA set: False
- Exit code 0, duration 1123ms, no error

## Concepts
- pytest plugin
- environment variable
- OLLAMA_API_KEY
- pytest_sessionstart

## Files
- `/Users/davec/.hermes/profiles/develop/cache/scratch/envstart.py`
- `/Users/davec/Work/freefall/tests/test_providers.py`

_Importance: 4 · Confidence: 1_
