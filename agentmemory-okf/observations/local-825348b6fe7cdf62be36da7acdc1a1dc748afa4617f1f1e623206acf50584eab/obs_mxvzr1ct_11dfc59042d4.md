---
type: CommandRun
title: Relaunched Freefall.app cleanly with local ollama model
description: Killed old process, relaunched app and CLI server, verified brain.log
resource: agentmemory://observation/obs_mxvzr1ct_11dfc59042d4
tags: ["Freefall app", "ollama:qwen3-vl:4b-instruct", "local AI model", "freefall.cli serve", "brain.log", "commandrun"]
timestamp: 2026-12-20T15:18:46.685931+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

A terminal command killed the previous Freefall process, relaunched the app bundle cleanly with environment variables unset, and waited for startup. The app and its Python CLI server came up successfully on port 8765 using the local ollama:qwen3-vl:4b-instruct model with a local decider, confirmed by brain.log output.

## Facts
- Killed process 40167, then relaunched /Users/davec/Work/freefall/app/build/Freefall.app with PYTHONPATH/VIRTUAL_ENV/CONDA_PREFIX unset
- New app process PID 41253; Python CLI PID 41256 running freefall.cli serve --host 127.0.0.1 --port 8765 --app-provider ollama:qwen3-vl:4b-instruct
- Python 3.13.9 from /Users/davec/Work/freefall/.venv/bin/python
- brain listening on ws://127.0.0.1:8765/v1/session with provider=ollama:qwen3-vl:4b-instruct, decider=local
- Local model triggers offline 'local' safety checker instead of openai:gpt-6-luna; push-to-talk does not send voice to openai:gpt-4o-mini-transcribe
- Log tail from ~/Library/Logs/Freefall/brain.log; exit code 0, no error

## Concepts
- Freefall app
- ollama:qwen3-vl:4b-instruct
- local AI model
- freefall.cli serve
- brain.log

## Files
- `/Users/davec/Work/freefall/app/build/Freefall.app`
- `/Users/davec/Work/freefall/.venv/bin/python`
- `~/Library/Logs/Freefall/brain.log`

_Importance: 5 · Confidence: 1_
