---
type: CommandRun
title: Started freefall-client guide-mode background session
description: Connects to local brain WebSocket and runs a single TTS query about scree slopes
resource: agentmemory://observation/obs_mxxhaq07_d634c200e26b
tags: ["freefall client", "WebSocket brain session", "TTS (text-to-speech)", "guide mode", "commandrun"]
timestamp: 2026-12-21T16:17:44.743449+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 4
confidence: 1
---
# Summary

A background process was launched to connect the freefall-client to a local brain WebSocket server in guide mode with system TTS enabled. It sends a single query asking for a three-sentence explanation of a scree slope, with output logged to a scratch file. The process is configured to notify on completion.

## Facts
- Command: app/build/freefall-client connect --brain ws://127.0.0.1:8765/v1/session --mode guide --no-capture --tts system --text "In three sentences, explain what a scree slope is. Answer in plain prose." --once 90
- Working directory: /Users/davec/Work/freefall
- Output redirected to /Users/davec/.hermes/profiles/develop/cache/scratch/client_guide.log
- Background process started with session_id proc_1fa4c30b3737, pid 24873
- notify_on_complete: true, timeout: 150s
- Mode: guide, TTS: system, capture disabled, single run with 90-second limit

## Concepts
- freefall client
- WebSocket brain session
- TTS (text-to-speech)
- guide mode

## Files
- `/Users/davec/Work/freefall/app/build/freefall-client`
- `/Users/davec/.hermes/profiles/develop/cache/scratch/client_guide.log`

_Importance: 4 · Confidence: 1_
