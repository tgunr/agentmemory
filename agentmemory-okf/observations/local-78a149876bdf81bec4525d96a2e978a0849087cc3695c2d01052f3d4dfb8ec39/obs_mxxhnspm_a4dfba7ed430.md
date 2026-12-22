---
type: Search
title: Keychain usage patterns in Freefall Swift app
description: Grep across app/Sources for KeychainStore.read, SecItemCopyMatching, and service/account strings
resource: agentmemory://observation/obs_mxxhnspm_a4dfba7ed430
tags: ["Keychain", "SecItemCopyMatching", "kSecAttrService / kSecAttrAccount", "API key storage", "UserDefaults suite", "Swift macOS app", "search"]
timestamp: 2026-12-21T16:27:54.778305+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 4
confidence: 1
---
# Summary

A grep was run to map how the Freefall macOS/Swift app stores secrets and config. Results show the OpenAI API key is lazily read from the Keychain via KeychainStore.read in AppState, while KeychainWrite.swift implements SecItemCopyMatching lookups against service "ai.freefall.app" with the env var name as account. These findings clarify the keychain and preferences architecture for any subsequent changes.

## Facts
- app/Sources/FreefallApp/AppState.swift lines 278, 291, 931 pass KeychainStore.read(account: "OPENAI_API_KEY") as a closure into speech settings, Speech.make(openAIKey:), and cfg.speechKey.
- app/Sources/FreefallClient/KeychainWrite.swift line 17 defines service = ProcessInfo.processInfo.environment["FREEFALL_KEYCHAIN_SERVICE"] ?? "ai.freefall.app"; account is the env var name.
- KeychainWrite.swift uses kSecClassGenericPassword queries with kSecAttrService/kSecAttrAccount and SecItemCopyMatching for read (line 33-37), existence check (line 42-44), and update/add (lines 49-59).
- KeychainWrite.swift line 65 exposes keys(for accounts:read:) -> [String: String], with read closure defaulting to KeychainStore.read.
- Other UserDefaults suite identifiers found: "ai.freefall.app-notes" (DispatchQueue in FreefallAppModel.swift line 14), "ai.freefall.app.onboarding-render" (OnboardingRender.swift:147), "ai.freefall.app.selftest" (SelfTest.swift:27), "ai.freefall.app.shots" (Shots.swift:10).

## Concepts
- Keychain
- SecItemCopyMatching
- kSecAttrService / kSecAttrAccount
- API key storage
- UserDefaults suite
- Swift macOS app

## Files
- `app/Sources/FreefallApp/AppState.swift`
- `app/Sources/FreefallClient/KeychainWrite.swift`
- `app/Sources/FreefallApp/FreefallAppModel.swift`
- `app/Sources/FreefallApp/OnboardingRender.swift`
- `app/Sources/FreefallApp/SelfTest.swift`
- `app/Sources/FreefallApp/Shots.swift`

_Importance: 4 · Confidence: 1_
