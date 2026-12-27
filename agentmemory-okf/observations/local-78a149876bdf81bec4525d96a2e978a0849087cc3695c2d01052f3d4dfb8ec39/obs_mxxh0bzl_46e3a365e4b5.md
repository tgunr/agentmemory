---
type: CommandRun
title: Searched voice settings usage across Freefall sources
description: Located persisted voice settings and UI bindings in AppState, SettingsView, onboarding, and app entry code
resource: agentmemory://observation/obs_mxxh0bzl_46e3a365e4b5
tags: ["Swift settings persistence", "voice configuration", "onboarding flow", "commandrun"]
timestamp: 2026-12-21T16:09:40.017203+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 4
confidence: 1
---
# Summary

The grep identified all direct uses of the persisted voice settings across the app. These references span loading defaults, settings UI, onboarding flow, and test-reply playback, indicating voice configuration is centralized in AppState and consumed by multiple views.

## Facts
- AppState loads voiceOn, voiceEngine, voiceName, and voiceRate from persisted settings, defaulting to voice off, system engine, empty name, and rate 0.5
- SettingsView binds voiceOn, voiceEngine, voiceName, and voiceRate to UI controls and disables controls when voice is off
- OnboardingVoiceStep binds the voice toggle and resets voiceName when changing engine
- OnboardingRender sets voiceOn true in one path and false with system engine in another
- OnboardingView calls playTestReply when voiceOn is enabled

## Concepts
- Swift settings persistence
- voice configuration
- onboarding flow

## Files
- `app/Sources/FreefallApp/AppState.swift`
- `app/Sources/FreefallApp/SettingsView.swift`
- `app/Sources/FreefallApp/OnboardingVoiceStep.swift`
- `app/Sources/FreefallApp/OnboardingRender.swift`
- `app/Sources/FreefallApp/OnboardingView.swift`

_Importance: 4 · Confidence: 1_
