---
type: Search
title: Grep search for OpenAI API key usage in Swift sources
description: Ran in /Users/davec/Work/freefall
resource: agentmemory://observation/obs_mxw2mre1_dd419112af5d
tags: ["OpenAI API key", "KeychainStore", "provider registration", "speech/voice integration", "search"]
timestamp: 2026-12-20T16:39:25.993346+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 4
confidence: 1
---
# Summary

A grep search across Freefall's Swift sources found OPENAI_API_KEY used extensively for provider registration, speech/voice features, live models, and onboarding UI. The key is retrieved from KeychainStore or process environment and injected into AppState, SettingsView, BrainLaunch, Connect, and Speech modules. This shows OpenAI is integrated as both a text provider and cloud voice option, with keys kept in the login Keychain and never sent over the network except to OpenAI.

## Facts
- Command: grep -rn "OpenAI key\|OpenAI API key\|OPENAI_API_KEY" app/Sources --include=*.swift | head -25
- Duration: 118 ms, status ok, no error
- Task ID: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
- OPENAI_API_KEY referenced in AppState.swift, SettingsView.swift, OnboardingVoiceStep.swift, OnboardingAgentStep.swift, Connect.swift, Disclosure.swift, BrainLaunch.swift, Speech.swift
- Key is read from KeychainStore and ProcessInfo environment, used for OpenAI provider registration, voice/speech, and live models

## Concepts
- OpenAI API key
- KeychainStore
- provider registration
- speech/voice integration

## Files
- `app/Sources/FreefallApp/AppState.swift`
- `app/Sources/FreefallApp/SettingsView.swift`
- `app/Sources/FreefallApp/OnboardingVoiceStep.swift`
- `app/Sources/FreefallApp/OnboardingAgentStep.swift`
- `app/Sources/freefall-client/Connect.swift`
- `app/Sources/FreefallCore/Disclosure.swift`
- `app/Sources/FreefallCore/BrainLaunch.swift`
- `app/Sources/FreefallClient/Speech.swift`

_Importance: 4 · Confidence: 1_
