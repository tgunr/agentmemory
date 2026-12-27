---
type: FileRead
title: Read OnboardingAgentStep.swift (Freefall onboarding Step 1)
description: OnboardingView extension: provider selection, key checking, demo model, first-look hint
resource: agentmemory://observation/obs_mxw0vano_40f2db8e03aa
tags: ["SwiftUI onboarding", "keychain draft", "provider selection", "fileread"]
timestamp: 2026-12-20T15:50:04.980770+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 3
confidence: 1
---
# Summary

Read the onboarding Step 1 (Agent) view code. It handles provider selection (signed-in CLIs first, then manual providers), key draft/checking flow, disclosure data-line computation, and demo/first-look affordances.

## Facts
- File: /Users/davec/Work/freefall/app/Sources/FreefallApp/OnboardingAgentStep.swift
- KeyCheckPhase enum: idle, checking, done(KeyCheck.Verdict)
- manualProviders: OpenAI, Anthropic, Gemini, OpenRouter, DeepSeek, Local (Ollama)
- showManual folds when signed-in CLIs exist; opens when nothing signed in or manual provider already has key
- dataLine computes disclosure recipients per provider using Disclosure.recipients
- pick changes provider via state.chooseModel, resets keyDraft and keyCheck on provider change
- demoLine: "Demo runs on this Mac and never acts..."
- firstLookHint describes dry run with no model/key/permission

## Concepts
- SwiftUI onboarding
- keychain draft
- provider selection

## Files
- `/Users/davec/Work/freefall/app/Sources/FreefallApp/OnboardingAgentStep.swift`

_Importance: 3 · Confidence: 1_
