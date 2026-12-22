---
type: FileRead
title: Read Freefall brain log: Gemini Live failures due to depleted credits
description: Log reveals local venv, active model provider, websocket endpoint, and repeated Gemini Live startup errors
resource: agentmemory://observation/obs_mxxgjt8k_6764ac032c75
tags: ["Freefall app brain", "Gemini Live WebSocket", "prepaid credits exhausted (HTTP 1011)", "KILO_API_KEY / Keychain", "Python venv (3.13.9)", "fileread"]
timestamp: 2026-12-21T15:56:49.220706+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 3
confidence: 1
---
# Summary

A read of the Freefall brain log shows the app's local Python environment, its KILO-based model configuration, and the local websocket endpoint. The key operational detail is that Gemini Live sessions crash repeatedly because prepaid AI credits are exhausted, so live functionality falls back to the kilo provider.

## Facts
- Brain runs on /Users/davec/Work/freefall/.venv/bin/python (Python 3.13.9, venv at /Users/davec/Work/freefall/.venv)
- Model kilo:kilo-auto/efficient uses KILO_API_KEY sourced from Freefall.app Keychain
- Spoken language set to English (en)
- Brain listening on ws://127.0.0.1:8765/v1/session with provider=kilo:kilo-auto/efficient and decider=openai:gpt-6-luna
- Live startup failed repeatedly for gemini-live:gemini-live-1 and gemini-4-live with ProviderError: Gemini Live WebSocket closed (code=1011, reason=Your prepayment credits are depleted)

## Concepts
- Freefall app brain
- Gemini Live WebSocket
- prepaid credits exhausted (HTTP 1011)
- KILO_API_KEY / Keychain
- Python venv (3.13.9)

## Files
- `/Users/davec/Library/Logs/Freefall/brain.1.log`

_Importance: 3 · Confidence: 1_
