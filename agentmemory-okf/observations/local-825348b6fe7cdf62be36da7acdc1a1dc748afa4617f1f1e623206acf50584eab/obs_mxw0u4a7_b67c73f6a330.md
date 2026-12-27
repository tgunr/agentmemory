---
type: CommandRun
title: Search DeepSeek provider references in Freefall
description: Grep across Swift app/core and Rust clients for DeepSeek integration
resource: agentmemory://observation/obs_mxw0u4a7_b67c73f6a330
tags: ["DeepSeek provider integration", "API key configuration", "data disclosure consent", "provider routing", "Swift and Rust client code", "onboarding manual providers", "commandrun"]
timestamp: 2026-12-20T15:49:10.063716+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 3
confidence: 1
---
# Summary

A repository-wide grep located the DeepSeek provider implementation and its associated tests in both Swift and Rust components. The results show consistent vendor routing, API key handling, default model, and disclosure-consent behavior across app, core, and client code.

## Facts
- Search command ran in /Users/davec/Work/freefall with grep -rn for deepseek/DeepSeek over app/Sources, app/Tests, and clients/core/src, limited to Swift and Rust files, piped through head -40.
- app/Sources/FreefallApp/OnboardingAgentStep.swift line 17 lists providers including OpenRouter, DeepSeek, and Local with Ollama.
- app/Sources/FreefallCore/KeyCheck.swift line 59 maps DeepSeek to a route with vendor deepseek, base https://api.deepseek.com, path /models, and bearer headers.
- app/Sources/FreefallCore/Disclosure.swift lines 17 and 38 map vendor deepseek to display name DeepSeek.
- app/Sources/FreefallCore/BrainLaunch.swift lines 52-53 define provider DeepSeek with vendor deepseek, key account DEEPSEEK_API_KEY, default model deepseek-flash, and key hint platform.deepseek.com/api_keys.
- app/Tests/FreefallCoreTests/BrainLaunchTests.swift line 15 expects BrainLaunch.spec for DeepSeek with empty model to equal deepseek:deepseek-flash.
- Disclosure tests expect DeepSeek selection to require consent: line 86 expects recipients [DeepSeek]; lines 121-130 test switching to DeepSeek asks again and shows New since you last agreed: DeepSeek.; line 132 expects DeepSeek plus OpenAI when an OpenAI key is present; lines 133-135 expect an OpenRouter model deepseek/deepseek-chat to display as OpenRouter (DeepSeek model).
- app/Tests/FreefallAppTests/OnboardingManualProvidersTests.swift line 6 notes prior hard-coded copy omitted DeepSeek and blocked a built-in key provider; lines 18-19 add a test configureManuallyOffersDeepSeek expecting manualProviders to contain an entry with value and title DeepSeek.
- clients/core/src/disclosure.rs lines 38 and 58 map deepseek to DeepSeek.

## Concepts
- DeepSeek provider integration
- API key configuration
- data disclosure consent
- provider routing
- Swift and Rust client code
- onboarding manual providers

## Files
- `app/Sources/FreefallApp/OnboardingAgentStep.swift`
- `app/Sources/FreefallCore/KeyCheck.swift`
- `app/Sources/FreefallCore/Disclosure.swift`
- `app/Sources/FreefallCore/BrainLaunch.swift`
- `app/Tests/FreefallCoreTests/BrainLaunchTests.swift`
- `app/Tests/FreefallCoreTests/DisclosureTests.swift`
- `app/Tests/FreefallAppTests/OnboardingManualProvidersTests.swift`
- `clients/core/src/disclosure.rs`

_Importance: 3 · Confidence: 1_
