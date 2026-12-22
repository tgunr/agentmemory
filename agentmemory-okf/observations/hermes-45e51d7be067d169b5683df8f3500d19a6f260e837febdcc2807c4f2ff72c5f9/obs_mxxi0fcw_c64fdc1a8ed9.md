---
type: conversation
title: Fixed repeated macOS keychain prompts on Freefall app launch
description: User saw three keychain dialogs every startup despite clicking "Always Allow"
resource: agentmemory://observation/obs_mxxi0fcw_c64fdc1a8ed9
tags: ["macOS Keychain", "SecItemCopyMatching", "code signing cdhash", "SecAccessCreate ACL", "keychain access control", "conversation"]
timestamp: 2026-12-21T16:37:44Z
source: agentmemory
session_id: hermes-45e51d7be067d169b5683df8f3500d19a6f260e837febdcc2807c4f2ff72c5f9
importance: 6
confidence: 1
---
# Summary

The user reported three keychain access prompts every time they opened the Freefall app, persisting even after clicking "Always Allow." Investigation found the items were created by older ad-hoc builds binding trust to per-build cdhash, so grants never persisted across rebuilds. The fix involved updating KeychainWrite.swift to create items with identity-based ACLs and safely retrust existing keys via a probe account, plus memoising key reads in AppState.swift to read each key once per launch.

## Facts
- Three keys saved under service ai.freefall.app: KILO_API_KEY, GEMINI_API_KEY, OPENAI_API_KEY
- BrainLaunch.brainKeyAccounts(provider:liveProvider:) performs separate SecItemCopyMatching with kSecReturnData for each key, causing three keychain dialogs per brain start
- Keychain items were created by older ad-hoc builds; macOS ties grant to that exact binary's cdhash, so "Always Allow" applied to a binary that no longer existed after each make app
- Current builds are signed with local identity using certificate-based requirement: identifier "ai.freefall.app" and certificate leaf = H"343e35…88fe"
- Both /Applications/Freefall.app and app/build/Freefall.app carry the same signed requirement, but keychain items still carried old per-build trust
- app/Sources/FreefallClient/KeychainWrite.swift: added explicit ACL (SecTrustedApplicationCreateFromPath(nil) + SecAccessCreate) for new items tied to signing identity, retrust(_:account:) rewrites existing items, canTrustItems() tests with throwaway acl-probe account before modifying real keys
- app/Sources/FreefallApp/AppState.swift: keysForBrain reads each account once per launch and memoises it to avoid repeated reads on brain restarts

## Concepts
- macOS Keychain
- SecItemCopyMatching
- code signing cdhash
- SecAccessCreate ACL
- keychain access control

## Files
- `app/Sources/FreefallClient/KeychainWrite.swift`
- `app/Sources/FreefallApp/AppState.swift`

_Importance: 6 · Confidence: 1_
