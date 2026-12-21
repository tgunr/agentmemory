---
type: CommandRun
title: OLLAMA_API_KEY leak detected in pytest log
description: Terminal command inspected /tmp/ff-pytest-detect.log after 240s sleep
resource: agentmemory://observation/obs_mxw23ecv_ea4c9bcca2d8
tags: ["API key leakage detection", "Environment variable exposure", "pytest log analysis", "commandrun"]
timestamp: 2026-12-20T16:24:22.639205+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 8
confidence: 1
---
# Summary

A terminal command inspected /tmp/ff-pytest-detect.log and confirmed that OLLAMA_API_KEY was leaked after running test_everyday_request_first_try[press-7]. The environment variable list still contains the key, and the log tail indicates multiple tasks were stopped due to command failure or denial. This represents a potential security exposure of API credentials during test execution.

## Facts
- Command: sleep 240; grep -n "LEAKED" -A 3 /tmp/ff-pytest-detect.log | head -10; tail -c 200 /tmp/ff-pytest-detect.log
- OLLAMA_API_KEY LEAKED AFTER: tests/bench/everyday_requests/test_everyday_requests.py::test_everyday_request_first_try[press-7]
- Env keys list includes OLLAMA_API_KEY alongside ABACUS_API_KEY, ANTHROPIC_API_KEY, GEMINI_API_KEY, OPENAI_API_KEY, and others
- Log tail shows tasks stopped: 1797096255400001 and 1797096255600001 with "command failed or denied"
- Command duration 240276 ms, exit code 0, no error

## Concepts
- API key leakage detection
- Environment variable exposure
- pytest log analysis

## Files
- `/tmp/ff-pytest-detect.log`
- `tests/bench/everyday_requests/test_everyday_requests.py`

_Importance: 8 · Confidence: 1_
