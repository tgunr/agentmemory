---
type: file_write
title: Wrote pytest env-leak detection script
description: Terminal created detect_env.py via cat heredoc
resource: agentmemory://observation/obs_mxw1y63s_21b966981baa
tags: ["pytest hooks", "environment variable leakage detection", "test teardown", "file_write"]
timestamp: 2026-12-20T16:20:18.664606+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

A terminal command wrote a Python scratch script that hooks pytest_runtest_teardown to detect when OLLAMA_API_KEY leaks into os.environ after tests. If detected, it reports the affected test nodeid and lists related environment keys. The write succeeded with exit code 0.

## Facts
- Created /Users/davec/.hermes/profiles/develop/cache/scratch/detect_env.py using terminal cat heredoc
- Script defines pytest_runtest_teardown hook to detect OLLAMA_API_KEY leakage after tests
- On leak, prints failing test nodeid and sorted env keys containing "API_KEY" or starting with "FREEFALL"
- Command completed with exit_code 0, no error, duration 512ms

## Concepts
- pytest hooks
- environment variable leakage detection
- test teardown

## Files
- `/Users/davec/.hermes/profiles/develop/cache/scratch/detect_env.py`

_Importance: 5 · Confidence: 1_
