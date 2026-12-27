---
type: CommandRun
title: Searched Freefall Swift sources for safety and OpenAI references
description: Terminal grep in /Users/davec/Work/freefall/app/Sources
resource: agentmemory://observation/obs_mxw2s0c4_1a385f86f57c
tags: ["OpenAI API integration", "macOS Keychain storage", "model provider selection", "Freefall app onboarding", "commandrun"]
timestamp: 2026-12-20T16:43:30.868980+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

A terminal grep command was executed to find safety-related and OpenAI references across the Freefall macOS app's Swift source files. The search revealed OpenAI is deeply integrated as the default model provider for speech-to-text, reply voice, and safety checking, with API keys stored in the macOS Keychain and passed to child brain processes as environment variables rather than transmitted over the network.

## Facts
- Command searched *.swift files for lines containing "safety" AND (key|openai|decider), then all Swift files for "OpenAI" excluding API key patterns
- AppState.swift:684 references OpenAI's speech-to-text and safety checker as read-only for "our own brain"
- AppState+FirstModel.swift:8 mentions model_picks.json saved key whose best model passed every safety check
- OpenAI is set as default provider ("OpenAI") in AppState.swift:475-477 and OnboardingRender.swift:89
- SettingsView.swift:235 states keys stay in login Keychain and are handed to the brain process as environment variables, never over network/files/logs
- OpenAI appears as speech/reply engine option in SettingsView.swift:403, OnboardingVoiceStep.swift:35, and OnboardingAgentStep.swift:16 alongside Anthropic and Gemini
- Task ID: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1e623206acf50584eab
- Command completed successfully (status: ok, duration: 143ms, no error)

## Concepts
- OpenAI API integration
- macOS Keychain storage
- model provider selection
- Freefall app onboarding

## Files
- `app/Sources/FreefallApp/AppState.swift`
- `app/Sources/FreefallApp/AppState+FirstModel.swift`
- `app/Sources/FreefallApp/OnboardingView.swift`
- `app/Sources/FreefallApp/SettingsView.swift`
- `app/Sources/FreefallApp/ChatGPTPlanOption.swift`
- `app/Sources/FreefallApp/OnboardingVoiceStep.swift`
- `app/Sources/FreefallApp/OnboardingRender.swift`
- `app/Sources/FreefallApp/OnboardingAgentStep.swift`
- `app/Sources/FreefallApp/main.swift`

_Importance: 5 · Confidence: 1_
