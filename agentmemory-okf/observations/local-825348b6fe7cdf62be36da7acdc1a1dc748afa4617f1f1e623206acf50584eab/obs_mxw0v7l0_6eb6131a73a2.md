---
type: FileRead
title: Read ModelChoice.swift model usability and offer logic
description: FreefallCore Swift model selection logic
resource: agentmemory://observation/obs_mxw0v7l0_6eb6131a73a2
tags: ["Swift", "model selection", "provider configuration", "API key management", "ChatGPT Codex CLI sign-in", "demo mode", "fileread"]
timestamp: 2026-12-20T15:50:00.996540+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 2
confidence: 1
---
# Summary

Inspected ModelChoice.swift to understand how Freefall detects a non-working model selection and constructs a user-facing offer. The logic covers demo-model messaging, API key requirements, ChatGPT plan fallback, and the default OpenRouter provider. This is foundational for model selection and onboarding behavior.

## Facts
- Read the first 120 lines of Sources/FreefallCore/ModelChoice.swift in /Users/davec/Work/freefall/app using sed.
- ModelChoice defines pure logic for whether the selected model can do real work and what to tell the user.
- demoNotice states the Demo model is scripted, shows a plan and where it would act, but never clicks or types.
- Offer is an Equatable, Sendable struct with optional provider, button title, and a note; needsRealModel returns true for scripted providers or providers without a saved key.
- offer prefers a usable ChatGPT Codex CLI sign-in, then a provider with an already-saved key, otherwise returns a Settings fallback offer.
- defaultProvider is "OpenRouter" as the benchmark best overall, matching the brain Config.provider.
- The command output was truncated after the defaultProvider declaration.

## Concepts
- Swift
- model selection
- provider configuration
- API key management
- ChatGPT Codex CLI sign-in
- demo mode

## Files
- `/Users/davec/Work/freefall/app/Sources/FreefallCore/ModelChoice.swift`

_Importance: 2 · Confidence: 1_
