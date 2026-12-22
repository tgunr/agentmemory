---
type: Search
title: Find speech/stop call sites in Freefall Swift app
description: Grep of app/Sources/FreefallClient and FreefallApp for stopSpeaking()/.stop(), excluding engine/capture/tap stops
resource: agentmemory://observation/obs_mxxgk5br_7c699de8b7db
tags: ["Swift", "stopSpeaking", "speech synthesis shutdown", "talk shortcut", "audio capture teardown", "search"]
timestamp: 2026-12-21T15:57:04.887185+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 3
confidence: 1
---
# Summary

A grep was run to map every speech/audio stop call site in the Freefall Swift app, filtering out engine/capture/tap stop calls to focus on voice shutdown. Results show speech teardown centralized in ClientSession.stopSpeaking(), invoked by AppState when the talk shortcut should silence Freefall at once. This matters for understanding how stopping speech interacts with session and brain lifecycle.

## Facts
- Command grepped app/Sources/FreefallClient and app/Sources/FreefallApp for "stopSpeaking()|.stop()", excluding engine.stop, node.stop, capturer?.stop, capture.stop, tap.stop; exit code 0, duration 117ms
- ClientSession.swift:244 has speaker?.stop(), :252 defines public func stopSpeaking() { speaker?.stop() }, and :257 calls stopSpeaking()
- AppState.swift:1348 calls session?.stopSpeaking() with comment that the talk shortcut silences Freefall immediately
- Other stop sites include Speech.swift:175 fallback?.stop(), AppState.swift:288 testVoice?.stop(), AppState.swift:412/847/857 brain.stop(), AppState.swift:1229 audioWatch.stop(), AppState.swift:1339/1373 mic.stop(), main.swift:297/325 state.stop()/brain.stop(), UpdateController.swift:238/278 state.brain.stop(), SelfTest.swift:110 state.brain.stop(), PopoverView.swift:293 Button { state.stop() }, OnboardingView.swift:81/122 testVoice?.stop()

## Concepts
- Swift
- stopSpeaking
- speech synthesis shutdown
- talk shortcut
- audio capture teardown

## Files
- `app/Sources/FreefallClient/ClientSession.swift`
- `app/Sources/FreefallClient/Speech.swift`
- `app/Sources/FreefallApp/AppState.swift`
- `app/Sources/FreefallApp/main.swift`
- `app/Sources/FreefallApp/UpdateController.swift`
- `app/Sources/FreefallApp/SelfTest.swift`
- `app/Sources/FreefallApp/PopoverView.swift`
- `app/Sources/FreefallApp/OnboardingView.swift`

_Importance: 3 · Confidence: 1_
