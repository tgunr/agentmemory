---
type: FileRead
title: Read OnDeviceSpeech.swift speech fallback module
description: FreefallClient source defining on-device speech recognition and fallback flow
resource: agentmemory://observation/obs_mxxgiy2j_297dd75c958f
tags: ["Swift", "Apple Speech Recognition / SFSpeechRecognizer", "on-device speech recognition", "speech-to-text fallback", "PCM16 audio", "async/await", "fileread"]
timestamp: 2026-12-21T15:56:08.827312+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 6
confidence: 1
---
# Summary

The read exposed the FreefallClient on-device speech fallback module: it defines a recognizer protocol, a fallback path order, and an Apple SFSpeechRecognizer implementation that transcribes already-recorded push-to-talk audio locally. This matters because the app uses it when the brain's configured speech-to-text and downloaded model cannot transcribe, preserving the original error for unsupported locales.

## Facts
- File defines public protocol OnDeviceRecognizer with supportsOnDevice(_:) returning Bool, authorize() async returning Bool, and transcribe(_ pcm: Data, locale: Locale) async throws returning String; transcribe expects 24 kHz mono PCM16 audio.
- SpeechFallback.Path is CaseIterable with order [.configured, .downloadedLocal, .appleOnDevice, .setUp]; choose(brainAsked:recognizer:locale:hasAudio:) returns .appleOnDevice only when brainAsked, audio exists, the recognizer supports the locale, and authorization succeeds; otherwise .setUp.
- SpeechFallback.notice is "Using Apple's on-device speech until your speech setting works (Settings > Voice)." and maxBytes is 120 * 24_000 * 2 (120 s at 24 kHz PCM16).
- locale(voiceLanguage:) uses Locale.current when voiceLanguage is empty, otherwise Locale(identifier:).
- OnDeviceSpeechError has cases notOnDevice, noAudio, nothingHeard; AppleOnDeviceSpeech uses SFSpeechRecognizer and always requires on-device recognition; tests use a fake recognizer and no microphone access.

## Concepts
- Swift
- Apple Speech Recognition / SFSpeechRecognizer
- on-device speech recognition
- speech-to-text fallback
- PCM16 audio
- async/await

## Files
- `/Users/davec/Work/freefall/app/Sources/FreefallClient/OnDeviceSpeech.swift`

_Importance: 6 · Confidence: 1_
