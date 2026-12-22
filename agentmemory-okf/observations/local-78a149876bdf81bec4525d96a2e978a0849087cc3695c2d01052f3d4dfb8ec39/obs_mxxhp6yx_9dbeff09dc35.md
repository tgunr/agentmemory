---
type: CommandRun
title: Inspected brain Keychain account logic in Freefall
description: Terminal grep/sed in /Users/davec/Work/freefall found how brain keys are selected
resource: agentmemory://observation/obs_mxxhp6yx_9dbeff09dc35
tags: ["Swift", "Keychain", "brain launch", "API key handling", "commandrun"]
timestamp: 2026-12-21T16:28:59.913682+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 4
confidence: 1
---
# Summary

The command inspected how the app selects and exposes Keychain accounts for the brain it launches. This clarifies that only the selected provider key, live model key, and OpenAI key are passed to the brain, while other saved keys remain in Keychain. It matters for diagnosing key inheritance and external-brain behavior.

## Facts
- AppState.swift line 687 defines keyAccountsForBrain by calling BrainLaunch.brainKeyAccounts(provider:liveProvider:).
- AppState.swift line 1103 defines brainAccounts as an empty array during firstLook, otherwise keyAccountsForBrain.
- BrainLaunch.swift keyAccounts is providers.compactMap(.keyAccount), covering all stored API key accounts under Settings Models API keys.
- BrainLaunch.brainKeyAccounts returns the selected provider key, the live provider key, and OPENAI_API_KEY, deduplicated.
- Live provider mapping uses GEMINI_API_KEY for gemini-live, gemini, and gemini-duplex, and OPENAI_API_KEY for openai-realtime, realtime, and openai; liveVendor is the prefix before the first colon lowercased.
- isInheritedAPIKeyEnv treats any name ending in _API_KEY or any Keychain account name as an inherited API key environment variable.

## Concepts
- Swift
- Keychain
- brain launch
- API key handling

## Files
- `/Users/davec/Work/freefall/app/Sources/FreefallApp/AppState.swift`
- `/Users/davec/Work/freefall/app/Sources/FreefallCore/BrainLaunch.swift`

_Importance: 4 · Confidence: 1_
