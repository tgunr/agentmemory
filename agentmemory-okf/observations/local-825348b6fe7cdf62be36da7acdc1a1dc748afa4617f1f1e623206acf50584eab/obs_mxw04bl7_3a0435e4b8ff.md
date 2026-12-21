---
type: CommandRun
title: Launched Freefall.app and verified running processes
description: Post-tool hook capturing terminal output from app startup and brain log check
resource: agentmemory://observation/obs_mxw04bl7_3a0435e4b8ff
tags: ["macOS app launch", "process verification", "local LLM inference", "ollama", "Freefall brain server", "WebSocket session", "commandrun"]
timestamp: 2026-12-20T15:29:06.475646+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

The terminal command launched Freefall.app on macOS, waited 20 seconds, then listed matching processes and tailed the brain log. Both the app binary and the Python CLI server are running, and the brain log confirms local ollama inference with offline safety checking instead of hosted OpenAI models.

## Facts
- Command ran in /Users/davec/Work/freefall with PYTHONPATH, VIRTUAL_ENV, and CONDA_PREFIX unset
- Freefall.app launched as process 47020 at /Users/davec/Work/freefall/app/build/Freefall.app/Contents/MacOS/Freefall
- Freefall CLI server running as process 47023: .venv/bin/python -m freefall.cli serve --host 127.0.0.1
- Brain log shows local ollama:qwen3-vl:4b-instruct model with offline 'local' safety checker
- Brain listening on ws://127.0.0.1:8765/v1/session with decider=local
- Command exit code was 0, duration 20340ms, no errors

## Concepts
- macOS app launch
- process verification
- local LLM inference
- ollama
- Freefall brain server
- WebSocket session

## Files
- `/Users/davec/Work/freefall/app/build/Freefall.app`
- `/Users/davec/Work/freefall/.venv/bin/python`
- `~/Library/Logs/Freefall/brain.log`

_Importance: 5 · Confidence: 1_
