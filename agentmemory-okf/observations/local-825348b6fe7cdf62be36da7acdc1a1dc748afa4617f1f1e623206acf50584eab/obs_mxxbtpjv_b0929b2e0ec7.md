---
type: CommandRun
title: Freefall app status check reveals Gemini Live credit exhaustion
description: Terminal inspected running Freefall process and brain logs
resource: agentmemory://observation/obs_mxxbtpjv_b0929b2e0ec7
tags: ["Freefall.app", "Gemini Live WebSocket", "AI Studio credits", "brain.log", "KILO_API_KEY", "commandrun"]
timestamp: 2026-12-21T13:44:32.923851+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

A terminal command checked whether Freefall was running and read the latest brain log. The app process is active and serving a WebSocket session, but repeated Gemini Live connections (gemini-live-1 and gemini-4-live) failed because Google AI Studio prepayment credits are depleted, which blocks live voice functionality.

## Facts
- Freefall.app is running with PID 43394 at /Applications/Freefall.app/Contents/MacOS/Freefall
- Brain Python is /Users/davec/Work/freefall/.venv/bin/python (Python 3.13.9 venv)
- Brain is listening on ws://127.0.0.1:8765/v1/session with provider kilo:kilo-auto/efficient and decider openai:gpt-6-luna
- Multiple Gemini Live WebSocket connections failed with code=1011 reason: prepayment credits are depleted
- Logs are stored in ~/Library/Logs/Freefall/ including brain.log and rotated brain.1-3.log files
- Model kilo:kilo-auto/efficient uses KILO_API_KEY from Freefall.app Keychain

## Concepts
- Freefall.app
- Gemini Live WebSocket
- AI Studio credits
- brain.log
- KILO_API_KEY

## Files
- `/Applications/Freefall.app/Contents/MacOS/Freefall`
- `~/Library/Logs/Freefall/brain.log`
- `/Users/davec/Work/freefall/.venv/bin/python`

_Importance: 5 · Confidence: 1_
