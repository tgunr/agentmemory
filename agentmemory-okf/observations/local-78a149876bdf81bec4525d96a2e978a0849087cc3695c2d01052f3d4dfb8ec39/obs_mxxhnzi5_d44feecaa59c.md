---
type: CommandRun
title: Located KeychainStore definition and Swift call sites in Freefall app
description: Terminal grep across app/Sources for KeychainStore references and the enum declaration
resource: agentmemory://observation/obs_mxxhnzi5_d44feecaa59c
tags: ["Swift macOS Keychain (SecItemAdd, SecItemUpdate)", "keychain service/account separation", "API key storage abstraction", "Swift package source layout (FreefallClient vs FreefallApp)", "commandrun"]
timestamp: 2026-12-21T16:28:03.581609+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 5
confidence: 1
---
# Summary

A grep was run to find where KeychainStore is used and where it is defined before modifying key-handling logic. The definition lives in FreefallClient/KeychainWrite.swift and is used widely by FreefallApp state, settings, and onboarding screens. This mapping clarifies which call sites depend on the service/account separation and the key-presence helpers.

## Facts
- KeychainStore is a public enum declared at app/Sources/FreefallClient/KeychainWrite.swift:16, so KeychainWrite.swift was excluded from usage grep results.
- KeychainStore.service defaults to ProcessInfo.processInfo.environment["FREEFALL_KEYCHAIN_SERVICE"] ?? "ai.freefall.app".
- save(_ value: String, account: String) returns Bool and uses SecItemUpdate/SecItemAdd with kSecClassGenericPassword, kSecAttrAccessibleWhenUnlocked, storing Data(value.utf8).
- Call sites include AppState.swift lines 278, 291, 382, 384, 388, 586, 695, 729, 931; SettingsView.swift lines 220, 228, 432; OnboardingAgentStep.swift:343.
- OnboardingRender.swift:106 overrides KeychainStore.service to "ai.freefall.onboarding-render".
- Common API used: read(account:), keys(for:), accounts(), has(account:), save(_:account:).

## Concepts
- Swift macOS Keychain (SecItemAdd, SecItemUpdate)
- keychain service/account separation
- API key storage abstraction
- Swift package source layout (FreefallClient vs FreefallApp)

## Files
- `app/Sources/FreefallClient/KeychainWrite.swift`
- `app/Sources/FreefallApp/AppState.swift`
- `app/Sources/FreefallApp/SettingsView.swift`
- `app/Sources/FreefallApp/OnboardingRender.swift`
- `app/Sources/FreefallApp/OnboardingAgentStep.swift`

_Importance: 5 · Confidence: 1_
