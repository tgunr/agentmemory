---
type: Search
title: Search freefall repo for TTS, speech, and readback references
description: Keyword search across /Users/davec/Work/freefall returned 61 matching files
resource: agentmemory://observation/obs_mxxgi4m2_f3bd20d9e62c
tags: ["text-to-speech", "speech synthesis", "speech-to-text", "readback", "Swift iOS client", "Python audio backend", "provider abstraction", "freefall protocol", "search"]
timestamp: 2026-12-21T15:55:30.650927+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 3
confidence: 1
---
# Summary

A broad keyword search across the freefall codebase located speech synthesis, text-to-speech, and readback references distributed across the Python audio/STT backend, Swift client, providers, protocol files, and voice tests. The result set is truncated, so the full 61-file scope is only partially visible. This establishes where speech and readback behavior is implemented or referenced for follow-up investigation.

## Facts
- search_files was run on /Users/davec/Work/freefall with pattern readback|readBack|read_back|speak|TTS|tts, limit 60, and output_mode files_only.
- The search reported total_count 61, indicating more matches than the truncated list displayed.
- Matches span Python backend modules including src/freefall/audio/voice.py, stt.py, utterance.py, early.py, live/openai.py, live/qwen.py, and providers such as chatgpt.py, gemini_live.py, kilo.py, and vercel.py.
- Swift client files were also matched, including app/Sources/FreefallClient/Speech.swift, Audio.swift, and ClientSession.swift, plus onboarding and settings code.
- Relevant protocol and documentation files appeared, including protocol/freefall-protocol.v1.json, README.md, and docs/release-notes/v0.3.0.md.
- Voice-related tests were matched, including tests/test_voice_e2e.py, tests/test_voice_local.py, tests/test_live_duplex.py, and tests/test_early_stt.py.
- The tool call completed successfully in 472 ms with no error.

## Concepts
- text-to-speech
- speech synthesis
- speech-to-text
- readback
- Swift iOS client
- Python audio backend
- provider abstraction
- freefall protocol

## Files
- `/Users/davec/Work/freefall/src/freefall/audio/voice.py`
- `/Users/davec/Work/freefall/src/freefall/audio/stt.py`
- `/Users/davec/Work/freefall/src/freefall/audio/utterance.py`
- `/Users/davec/Work/freefall/src/freefall/audio/early.py`
- `/Users/davec/Work/freefall/src/freefall/live/openai.py`
- `/Users/davec/Work/freefall/src/freefall/live/qwen.py`
- `/Users/davec/Work/freefall/app/Sources/FreefallClient/Speech.swift`
- `/Users/davec/Work/freefall/app/Sources/FreefallClient/Audio.swift`
- `/Users/davec/Work/freefall/app/Sources/FreefallClient/ClientSession.swift`
- `/Users/davec/Work/freefall/protocol/freefall-protocol.v1.json`
- `/Users/davec/Work/freefall/tests/test_voice_e2e.py`
- `/Users/davec/Work/freefall/tests/test_voice_local.py`
- `/Users/davec/Work/freefall/tests/test_live_duplex.py`
- `/Users/davec/Work/freefall/tests/test_early_stt.py`

_Importance: 3 · Confidence: 1_
