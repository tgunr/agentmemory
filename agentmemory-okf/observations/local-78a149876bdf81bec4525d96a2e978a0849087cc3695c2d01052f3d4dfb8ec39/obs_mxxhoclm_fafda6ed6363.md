---
type: CommandRun
title: Inspected Keychain helpers and AppState brain key injection
description: Reading Freefall Swift source to understand brain key handling and test seams
resource: agentmemory://observation/obs_mxxhoclm_fafda6ed6363
tags: ["KeychainStore", "SecItemDelete", "SecItemCopyMatching", "dependency injection", "test seams", "Swift", "brain process launch", "self-test", "commandrun"]
timestamp: 2026-12-21T16:28:20.554077+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 3
confidence: 1
---
# Summary

The command inspected Freefall's KeychainWrite helpers and AppState launch-time brain key handling. It confirmed that keychain access is isolated behind injectable closures and that report code collects secrets from saved accounts through brainKeys. This identifies the test seams used by SelfTest and clarifies how brain secrets are loaded at launch.

## Facts
- KeychainWrite.swift implements static delete(account:) that deletes a generic password under the app service and returns true only when SecItemDelete returns errSecSuccess.
- KeychainWrite.swift accounts() queries generic passwords with kSecReturnAttributes and kSecMatchLimitAll, extracts and sorts kSecAttrAccount values, and returns an empty array on failure or missing items.
- KeychainWrite.swift keys(for:read:) maps each requested account to its non-empty Keychain value using an injectable read closure that defaults to KeychainStore.read.
- AppState.swift line 382 defines brainKeys as a closure defaulting to KeychainStore.keys(for:); savedKeyAccounts defaults to KeychainStore.accounts(); keyIsSaved uses cached KeyPresence backed by KeychainStore.has(account:); readPermissions and listOllamaModels are also injectable test seams.
- AppState+Report.swift line 42 builds secrets as Array(brainKeys(BrainLaunch.everyKeyAccount(stored: savedKeyAccounts())).values), tying report secret collection to the injected brain key closure and saved accounts.
- SelfTest.swift line 47 overrides state.brainKeys to return an empty dictionary; related comments state --self-test performs no keychain reads and lists no saved accounts, while --shot answers key presence without the Keychain.
- The terminal command completed successfully with exit code 0 and no error.

## Concepts
- KeychainStore
- SecItemDelete
- SecItemCopyMatching
- dependency injection
- test seams
- Swift
- brain process launch
- self-test

## Files
- `app/Sources/FreefallClient/KeychainWrite.swift`
- `app/Sources/FreefallApp/AppState.swift`
- `app/Sources/FreefallApp/AppState+Report.swift`
- `app/Sources/FreefallApp/SelfTest.swift`

_Importance: 3 · Confidence: 1_
