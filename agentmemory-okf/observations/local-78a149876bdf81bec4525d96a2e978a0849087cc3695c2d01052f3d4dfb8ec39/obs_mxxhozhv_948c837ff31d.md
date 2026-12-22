---
type: Search
title: Located brainAccounts and keyAccount mappings in Freefall Swift codebase
description: Grep of AppState.swift and BrainLaunch.swift to trace brain session key plumbing
resource: agentmemory://observation/obs_mxxhozhv_948c837ff31d
tags: ["Swift", "Keychain API key storage", "provider abstraction", "brain launch session config", "search"]
timestamp: 2026-12-21T16:28:50.227068+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 2
confidence: 1
---
# Summary

A grep was run to understand how API key accounts flow into the brain launch session in the Freefall app. It confirmed that AppState derives the account list from keyAccountsForBrain (empty during first look) and passes a Keychain-reading closure into brain.ensure, while BrainLaunch maps each provider to an env-var-named Keychain account. This establishes the key plumbing for session start and first-look behavior.

## Facts
- AppState.swift line 1103: `var brainAccounts: [String] { firstLook ? [] : keyAccountsForBrain }`
- AppState.swift lines 815-818 pass `keys: { read(accounts) }` into `self.brain.ensure(brainURL:providerSpec:arguments:keys:done:)`
- AppState.swift lines 1106-1107: `brainProviderSpec` uses `BrainLaunch.spec(provider: OnboardingFlow.firstLookProvider, model: "")` during first look, otherwise `providerSpec`
- AppState.swift line 1113: `static func withoutCapture(_ base: SessionConfig, drawOnScreen: Bool)` sets `cfg.captureEnabled = false`; no input tap, no voice, no Keychain read; first look shows where the companion would act, self-test draws nothing
- BrainLaunch.swift Provider struct has `keyAccount: String?` with comment "Keychain account = env var name"
- Providers: OpenRouter→OPENROUTER_API_KEY, OpenAI→OPENAI_API_KEY, Anthropic→ANTHROPIC_API_KEY, Gemini→GEMINI_API_KEY, DeepSeek→DEEPSEEK_API_KEY, Kilo→KILO_API_KEY; Local/ollama, ChatGPTPlan/chatgpt, Demo/fake have nil keyAccount
- BrainLaunch.swift line 65: `static var keyAccounts: [String] { providers.compactMap(\.keyAccount) }`; key resolution logic at lines 78, 89 (name ends in `_API_KEY` or is a known keyAccount), 188 (`if let account = p.keyAccount, keySaved`), 271 (known list plus GEMINI_API_KEY and OPENAI_API_KEY)

## Concepts
- Swift
- Keychain API key storage
- provider abstraction
- brain launch session config

## Files
- `app/Sources/FreefallApp/AppState.swift`
- `app/Sources/FreefallCore/BrainLaunch.swift`

_Importance: 2 · Confidence: 1_
