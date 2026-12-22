---
type: CommandRun
title: Started background freefall client guide capture
description: Background terminal process launched against local brain WebSocket server
resource: agentmemory://observation/obs_mxxhc43k_146a1af5d3cb
tags: ["freefall client", "guide mode", "WebSocket session", "TTS system voice", "app capture", "commandrun"]
timestamp: 2026-12-21T16:18:49.664791+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 2
confidence: 1
---
# Summary

A background terminal process was started to run the freefall client in guide-capture mode against a local brain server, capturing the Finder app and speaking TTS output. The command returns immediately with a process ID and logs all output to a scratch log file for later inspection.

## Facts
- Command runs app/build/freefall-client connect from /Users/davec/Work/freefall
- Connects to ws://127.0.0.1:8765/v1/session in guide mode with TTS system and capture app targeting macOS Finder
- Prompt asks for a three-sentence plain-prose explanation of what a scree slope is; --once 90 limits run to 90 seconds
- Background process launched as session proc_e3cbd0d4fa85, PID 25863, with output redirected to /Users/davec/.hermes/profiles/develop/cache/scratch/client_guide2.log
- Notify on completion enabled; command timed out at 150 seconds

## Concepts
- freefall client
- guide mode
- WebSocket session
- TTS system voice
- app capture

## Files
- `/Users/davec/Work/freefall/app/build/freefall-client`
- `/Users/davec/.hermes/profiles/develop/cache/scratch/client_guide2.log`

_Importance: 2 · Confidence: 1_
