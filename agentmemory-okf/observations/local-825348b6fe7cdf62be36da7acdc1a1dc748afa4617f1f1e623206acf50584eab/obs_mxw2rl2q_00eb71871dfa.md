---
type: CommandRun
title: Freefall.app launched and brain CLI server started
description: Terminal command started Freefall, verified processes, and read readiness status
resource: agentmemory://observation/obs_mxw2rl2q_00eb71871dfa
tags: ["desktop automation", "WebSocket server", "macOS permissions", "Freefall", "commandrun"]
timestamp: 2026-12-20T16:43:11.090699+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

A terminal command launched Freefall.app, confirmed the GUI and CLI server processes are running, and inspected the brain log and readiness JSON. The brain server is active on localhost port 8765 using the Kilo provider, but screen-recording and accessibility permissions are still missing, which may limit functionality.

## Facts
- Command launched /Applications/Freefall.app and waited 8 seconds for startup
- Process 13915 is Freefall.app; process 13918 runs the CLI server with provider kilo:kilo-auto/efficient
- Brain is listening on ws://127.0.0.1:8765/v1/session with decider openai:gpt-6-luna
- Readiness reports problems: screen-recording and accessibility permissions not granted
- Microphone access is allowed; model key is saved in Keychain

## Concepts
- desktop automation
- WebSocket server
- macOS permissions
- Freefall

## Files
- `/Applications/Freefall.app`
- `/Users/davec/Library/Logs/Freefall/brain.log`
- `/Users/davec/Library/Application Support/Freefall/readiness.json`
- `/Users/davec/Work/freefall/.venv/bin/python`

_Importance: 5 · Confidence: 1_
