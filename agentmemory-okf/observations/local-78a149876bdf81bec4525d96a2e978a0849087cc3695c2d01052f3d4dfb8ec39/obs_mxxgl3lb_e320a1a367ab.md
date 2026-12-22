---
type: Search
title: Search speech code and 4000-char truncation in Freefall repo
description: grep across app/Tests, app/Sources for speech APIs and prefix(4_000) usages
resource: agentmemory://observation/obs_mxxgl3lb_e320a1a367ab
tags: ["Swift", "AVAudioFormat", "speech synthesis", "keyboard modifier flags", "audio chunking", "search"]
timestamp: 2026-12-21T15:57:49.295945+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 2
confidence: 1
---
# Summary

A terminal grep was run in /Users/davec/Work/freefall to locate speech-related code and 4000-character truncation points. Results show the audio pipeline uses 24 kHz mono PCM (float32 for live support, int16 for output/on-device) and speech text capped at 4000 characters, while keyboard modifiers use specific bit positions. This establishes the relevant speech, audio, and shortcut-parsing implementation details.

## Facts
- Speech-related references found in app/Tests/FreefallClientTests/SpokenReplyTests.swift and app/Tests/FreefallClientTests/GuideTests.swift (SystemSpeech/OpenAISpeech/SpeechSettings).
- Keys.swift defines modifier flag bits: shift 0x0002_0000, control 0x0004_0000, option 0x0008_0000, cmd 0x0010_0000, plus right variants.
- Shortcuts.swift:71 checks control flag via `raw & 0x0004_0000 != 0`.
- Speech.swift:160 truncates spoken text with `String(t.prefix(4_000))`.
- Audio.swift:8 outputFormat is AVAudioFormat PCMInt16, 24000 Hz, mono, interleaved; Audio.swift:48 init takes chunkMs: Int = 40 and sampleRate: Int = 24_000.
- LiveSupport.swift:203 uses AVAudioFormat PCMFloat32, 24000 Hz, mono, non-interleaved.
- OnDeviceSpeech.swift:43 maxBytes = 120 * 24_000 * 2; OnDeviceSpeech.swift:96 uses PCMInt16, 24000 Hz, mono, interleaved.
- CompanionTests.swift:100 asserts Shortcut.modifiers(fromFlags: 0x0004_0000 | 0x0010_0000) == [.control, .cmd].

## Concepts
- Swift
- AVAudioFormat
- speech synthesis
- keyboard modifier flags
- audio chunking

## Files
- `app/Sources/FreefallCore/Keys.swift`
- `app/Sources/FreefallCore/Shortcuts.swift`
- `app/Sources/FreefallClient/Speech.swift`
- `app/Sources/FreefallClient/Audio.swift`
- `app/Sources/FreefallClient/LiveSupport.swift`
- `app/Sources/FreefallClient/OnDeviceSpeech.swift`
- `app/Tests/FreefallCoreTests/CompanionTests.swift`
- `app/Tests/FreefallClientTests/SpokenReplyTests.swift`
- `app/Tests/FreefallClientTests/GuideTests.swift`

_Importance: 2 · Confidence: 1_
