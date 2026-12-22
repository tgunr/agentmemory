---
type: FileRead
title: Freefall brain log: Gemini Live credit failures and Whisper fallback
description: Read of /Users/davec/Library/Logs/Freefall/brain.log
resource: agentmemory://observation/obs_mxxgjt8k_97e02b39e9a8
tags: ["Python venv", "WebSocket", "Gemini Live", "provider credits depleted", "speech transcription fallback", "Whisper", "Freefall", "fileread"]
timestamp: 2026-12-21T15:56:49.220647+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 5
confidence: 1
---
# Summary

The Freefall brain log records the local Python environment and model configuration, but Gemini Live sessions repeatedly fail because prepaid credits are depleted. It also records a push-to-talk transcription failure and a fallback to local Whisper. This explains live voice startup and transcription issues.

## Facts
- Brain runs with /Users/davec/Work/freefall/.venv/bin/python using Python 3.13.9 in venv /Users/davec/Work/freefall/.venv
- Model kilo:kilo-auto/efficient uses an API key stored by Freefall.app in Keychain; spoken language is English (en)
- Brain listens on ws://127.0.0.1:8765/v1/session with provider kilo:kilo-auto/efficient and decider openai:gpt-6-luna
- Repeated Live startup failures for gemini-live:gemini-live-1 and gemini-live:gemini-4-live show WebSocket closed code 1011 with reason that prepayment credits are depleted, pointing to AI Studio to manage the project
- Push-to-talk transcription failed for openai:gpt-4o-mini-transcribe with RuntimeError and fell back to whisper:turbo on this computer

## Concepts
- Python venv
- WebSocket
- Gemini Live
- provider credits depleted
- speech transcription fallback
- Whisper
- Freefall

## Files
- `/Users/davec/Library/Logs/Freefall/brain.log`

_Importance: 5 · Confidence: 1_
