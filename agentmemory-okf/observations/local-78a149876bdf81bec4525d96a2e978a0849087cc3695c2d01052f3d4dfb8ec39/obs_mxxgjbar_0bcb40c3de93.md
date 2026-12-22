---
type: discovery
title: Located VoicePlayer audio pipeline in FreefallClient
description: Explored app/Sources/FreefallClient and grepped for VoicePlayer usage
resource: agentmemory://observation/obs_mxxgjbar_0bcb40c3de93
tags: ["Swift", "audio playback", "PCM16 24 kHz mono", "PCMSink protocol", "VoicePlayer", "text-to-speech", "discovery"]
timestamp: 2026-12-21T15:56:25.971985+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 5
confidence: 1
---
# Summary

A terminal listing and grep of the FreefallClient Swift sources revealed how streamed speech audio flows into playback: Speech.swift feeds PCM16 24 kHz mono audio through a PCMSink, with VoicePlayer as the default sink and ClientSession holding a lazy instance. This establishes the audio playback architecture for subsequent work.

## Facts
- Speech.swift line 101 documents that streamed PCM16 24 kHz mono audio is sent to VoicePlayer, which plays it.
- Speech.swift line 107 declares `extension VoicePlayer: PCMSink {}`.
- Speech.swift line 133 defines `public init(key: String, voice: String = "alloy", rate: Double = 0.5, sink: PCMSink = VoicePlayer(), ...)`.
- LiveSupport.swift line 200 declares `public final class VoicePlayer`.
- ClientSession.swift line 177 has `lazy var voice = VoicePlayer()`.
- FreefallClient source files include Audio.swift, Speech.swift, OnDeviceSpeech.swift, LiveSupport.swift, ClientSession.swift, and others in app/Sources/FreefallClient/.

## Concepts
- Swift
- audio playback
- PCM16 24 kHz mono
- PCMSink protocol
- VoicePlayer
- text-to-speech

## Files
- `app/Sources/FreefallClient/Speech.swift`
- `app/Sources/FreefallClient/LiveSupport.swift`
- `app/Sources/FreefallClient/ClientSession.swift`
- `app/Sources/FreefallClient/Audio.swift`
- `app/Sources/FreefallClient/OnDeviceSpeech.swift`

_Importance: 5 · Confidence: 1_
