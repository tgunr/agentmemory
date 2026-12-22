---
type: CommandRun
title: Directory listing of freefall Swift and Python sources
description: Inspected source layout under /Users/davec/Work/freefall to map client and backend modules
resource: agentmemory://observation/obs_mxxgidps_3b2b84c982e1
tags: ["Swift macOS client", "Python agent loop", "audio pipeline VAD STT", "LLM provider adapters", "accessibility automation", "commandrun"]
timestamp: 2026-12-21T15:55:42.448386+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 3
confidence: 1
---
# Summary

The agent ran a directory listing across the Swift client app and three Python backend packages of the freefall project. This mapped the modular layout: a SwiftUI/Accessibility client, a brain loop with prompt and streaming guard, a live multi-provider layer (Gemini, OpenAI, Qwen, fake), and an audio pipeline with VAD, STT, and voice components. Useful for understanding where client-server or provider integration logic lives.

## Facts
- app/Sources/FreefallClient contains Swift files including ApplicationNames.swift, Audio.swift, AX.swift, BrainConnection.swift, BrainProcess.swift, Capture.swift, ClientSession.swift, Companion.swift, Displays.swift, Elements.swift, EventPoster.swift, Executor.swift, FrameGate.swift, InjectedInput.swift, InputTap.swift, KeyboardLayout.swift, KeychainDraft.swift, KeychainWrite.swift, LiveSupport.swift, OnDeviceSpeech.swift, OwnWindows.swift, PermissionAdvance.swift, ProcessIdentity+Darwin.swift, SecureFieldMask.swift, Speech.swift, and a UI subdirectory
- src/freefall/audio contains __init__.py, nearly.py, local_speech.py, sources.py, stt.py, utterance.py, vad.py, voice.py plus a __pycache__ directory
- src/freefall/brain contains __init__.py, loop.py, prompt.py, stream_guard.py plus a __pycache__ directory
- src/freefall/live contains __init__.py, agent.py, base.py, fake.py, gemini.py, interactions.py, openai.py, qwen.py, resolve.py plus a __pycache__ directory
- Command exited with code 0 and produced no errors

## Concepts
- Swift macOS client
- Python agent loop
- audio pipeline VAD STT
- LLM provider adapters
- accessibility automation

## Files
- `/Users/davec/Work/freefall/src/freefall/brain`
- `/Users/davec/Work/freefall/src/freefall/live`
- `/Users/davec/Work/freefall/src/freefall/audio`
- `/Users/davec/Work/freefall/app/Sources/FreefallClient`
- `/Users/davec/Work/freefall/src/freefall/brain/loop.py`
- `/Users/davec/Work/freefall/src/freefall/live/agent.py`
- `/Users/davec/Work/freefall/src/freefall/audio/stt.py`
- `/Users/davec/Work/freefall/app/Sources/FreefallClient/BrainConnection.swift`

_Importance: 3 · Confidence: 1_
