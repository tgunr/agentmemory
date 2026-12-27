---
type: discovery
title: Freefall brain service running but Gemini Live credits depleted
description: Port 8765 listener active; repeated provider failures in brain.log
resource: agentmemory://observation/obs_mxxh7hz8_f7ac94b72f17
tags: ["Gemini Live", "WebSocket 1011", "prepayment credits depleted", "transcription fallback", "whisper turbo", "Freefall brain service", "discovery"]
timestamp: 2026-12-21T16:15:14.372343+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 7
confidence: 1
---
# Summary

A health check after a 6-second wait confirmed the Freefall brain process is up on port 8765, but its log shows Gemini Live providers cannot start because prepayment credits are depleted, and OpenAI transcription is failing with a fallback to local Whisper turbo. These are operational blockers affecting voice/live features.

## Facts
- python3.1 (PID 22949) is listening on 127.0.0.1:8765
- Gemini Live WebSocket closed with code 1011: prepayment credits depleted for gemini-live:gemini-live-1 and gemini-live:gemini-4-live
- OpenAI transcription (gpt-4o-mini-transcribe) failed with RuntimeError; system fell back to local whisper:turbo
- Errors repeated across multiple Live startup attempts in /Users/davec/Library/Logs/Freefall/brain.log

## Concepts
- Gemini Live
- WebSocket 1011
- prepayment credits depleted
- transcription fallback
- whisper turbo
- Freefall brain service

## Files
- `/Users/davec/Library/Logs/Freefall/brain.log`

_Importance: 7 · Confidence: 1_
