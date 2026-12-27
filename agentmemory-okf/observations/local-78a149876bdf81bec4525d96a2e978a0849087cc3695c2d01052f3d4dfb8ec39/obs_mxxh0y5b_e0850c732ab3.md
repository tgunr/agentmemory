---
type: Search
title: Search Audio.swift for voice processing and audio engine APIs
description: Located start/stop, AVAudioEngine, installTap references in FreefallClient/Audio.swift
resource: agentmemory://observation/obs_mxxh0y5b_e0850c732ab3
tags: ["AVAudioEngine", "installTap", "audio capture", "format mismatch", "search"]
timestamp: 2026-12-21T16:10:08.735762+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 2
confidence: 1
---
# Summary

A grep of Audio.swift located the AVAudioEngine-based capture implementation, including tap installation on bus 0, and several start/stop entry points (public and mutating). The comments highlight two known failure modes: duplicate taps on bus 0 and format mismatch at 48 kHz input sample rate. No voice processing calls were matched by this search.

## Facts
- File searched: app/Sources/FreefallClient/Audio.swift
- Line 143: func start(); line 144: func stop()
- Line 150: let engine = AVAudioEngine()
- Line 163: public func start(); line 173: input.installTap(onBus: 0, bufferSize: 1024, format: fmt)
- Line 178: comment noting only one tap allowed on bus 0, otherwise AVAudioEngine raises an uncaught exception
- Line 188: comment noting installTap raises "format mismatch" when input runs at 48 kHz
- Line 195: public func stop()
- Line 226: public mutating func start(now: TimeInterval); line 232: public mutating func stop()
- No matches for setVoiceProcessing or voiceProcessing in this grep output

## Concepts
- AVAudioEngine
- installTap
- audio capture
- format mismatch

## Files
- `app/Sources/FreefallClient/Audio.swift`

_Importance: 2 · Confidence: 1_
