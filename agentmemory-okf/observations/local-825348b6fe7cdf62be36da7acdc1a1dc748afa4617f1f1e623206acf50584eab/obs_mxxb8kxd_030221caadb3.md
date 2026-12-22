---
type: CommandRun
title: Freefall app relaunched and verified running on port 8765
description: Terminal command quit Freefall via osascript, relaunched it, and confirmed brain server status
resource: agentmemory://observation/obs_mxxb8kxd_030221caadb3
tags: ["Freefall local LLM server", "macOS app relaunch via osascript", "Python venv execution", "WebSocket session endpoint", "kilo provider", "commandrun"]
timestamp: 2026-12-21T13:28:07.153291+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

A terminal command gracefully quit the Freefall application, waited, then relaunched it and verified the local brain server was healthy. The server is serving WebSocket sessions on localhost:8765 using the kilo provider and gpt-6-luna decider, with one existing run session logged in the runs directory.

## Facts
- Command used osascript to quit Freefall, then relaunched /Applications/Freefall.app after an 8-second wait
- Freefall relaunched successfully with PID 31770 running python -m freefall.cli serve --host 127.0.0.1 --port 8765
- Python environment: /Users/davec/Work/freefall/.venv/bin/python (Python 3.13.9)
- Brain server listening on ws://127.0.0.1:8765/v1/session with provider kilo:kilo-auto/efficient and decider openai:gpt-6-luna
- STT configured as whisper:turbo with spoken language en; KILO_API_KEY sourced from Freefall.app Keychain
- Runs directory at ~/Library/Application Support/Freefall/runs/ contains one session file: s_ada74707877d4f4a9283eafb87560d7f.jsonl
- Command exit code 0; required user approval because osascript can quit apps without saving

## Concepts
- Freefall local LLM server
- macOS app relaunch via osascript
- Python venv execution
- WebSocket session endpoint
- kilo provider

## Files
- `/Applications/Freefall.app`
- `/Users/davec/Work/freefall/.venv/bin/python`
- `/Users/davec/Library/Logs/Freefall/brain.log`
- `/Users/davec/Library/Application Support/Freefall/runs/s_ada74707877d4f4a9283eafb87560d7f.jsonl`

_Importance: 5 · Confidence: 1_
