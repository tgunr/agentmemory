---
type: FileRead
title: Read Speech.swift: speech engine protocol, settings, and implementations
description: FreefallClient Speech.swift read; defines on-device AVSpeechSynthesizer and optional OpenAI cloud TTS
resource: agentmemory://observation/obs_mxxgiabd_5156f83cc3bb
tags: ["Swift", "AVSpeechSynthesizer", "text-to-speech (TTS)", "speech engine protocol", "OpenAI text-to-speech API", "Swift concurrency Sendable", "settings/fallback pattern", "fileread"]
timestamp: 2026-12-21T15:55:38.041100+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 2
confidence: 1
---
# Summary

The read surfaced the Swift speech module for the FreefallClient target, documenting the architecture of spoken replies: a pluggable SpeechEngine protocol with a default on-device implementation and an optional OpenAI cloud implementation that falls back locally. This establishes the TTS abstraction, settings defaults, and key/fallback behavior that callers likely depend on.

## Facts
- File defines `SpeechEngine` protocol (AnyObject) with `name`, `speak(_:)`, and `stop()`; `stop()` silences either engine at once (talk shortcut, Esc).
- `SpeechSettings` is Equatable and Sendable; `enabled` defaults to false (spoken replies opt-in), `engine` enum has `.system` (default, on-device) and `.openai` (cloud, optional), `voice: String?`, `rate: Double = 0.5` (0...1, 0.5 normal).
- `SpeechSettings.cloudVoices` = ["alloy", "ash", "coral", "echo", "fable", "nova", "onyx", "sage", "shimmer"]; cloud speech requires a non-empty trimmed OpenAI key, otherwise falls back to on-device voice; invalid cloud voice falls back to "alloy".
- `Speech.make(_:openAIKey:)` returns nil when settings disabled, else builds `SystemSpeech` or `OpenAISpeech` with `fallback: local` (OpenAISpeech streams PCM and starts playing on first chunk).
- `SystemSpeech` wraps `AVSpeechSynthesizer`; constructor maps a voice identifier via `AVSpeechSynthesisVoice(identifier:)` and converts 0...1 rate to `AVSpeechUtteranceMinimumSpeechRate`...`MaximumSpeechRate` scale (utterance scale default 0.5).

## Concepts
- Swift
- AVSpeechSynthesizer
- text-to-speech (TTS)
- speech engine protocol
- OpenAI text-to-speech API
- Swift concurrency Sendable
- settings/fallback pattern

## Files
- `/Users/davec/Work/freefall/app/Sources/FreefallClient/Speech.swift`

_Importance: 2 · Confidence: 1_
