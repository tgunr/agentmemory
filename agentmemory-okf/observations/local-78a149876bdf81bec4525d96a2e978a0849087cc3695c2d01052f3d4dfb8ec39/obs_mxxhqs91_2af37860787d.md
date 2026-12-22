---
type: file_edit
title: Add per-launch Keychain memoization and one-time retrust in AppState.swift
description: Patch to Freefall app AppState.swift caching keychain reads and retrusting saved keys
resource: agentmemory://observation/obs_mxxhqs91_2af37860787d
tags: ["Swift", "Keychain caching", "macOS keychain ACL trust", "UserDefaults versioning", "brain restart", "file_edit"]
timestamp: 2026-12-21T16:30:14.149077+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 6
confidence: 1
---
# Summary

The patch introduced a per-launch memoization layer in Freefall's AppState so Keychain dialogs are asked only once per launch for the brain, and brain restarts reuse cached secrets. It also added a one-time retrust mechanism keyed to a UserDefaults version so later builds with the same app identity stop prompting macOS. The change aims to avoid repeated macOS keychain prompts during model changes and reconnects.

## Facts
- Patch applied successfully to /Users/davec/Work/freefall/app/Sources/FreefallApp/AppState.swift.
- Added private var keyMemo: [String: String] = [:] caching Keychain values per launch by account.
- Added func keysForBrain(_ accounts: [String]) -> [String: String] that returns values for the requested accounts, reading each account at most once via KeychainStore.read(account:) and skipping missing or empty values; memoized entries are reused on brain restarts.
- Added private func retrustKeysOnce(_ keys: [String: String]) that runs once per KeychainStore.trustVersion when the defaults keychainTrustVersion is below KeychainStore.trustVersion and KeychainStore.canTrustItems() is true, rewriting items with an ACL trusting the app signature via KeychainStore.retrust(value, account:); if any item fails it logs via NSLog and does not advance the version, otherwise it sets keychainTrustVersion to KeychainStore.trustVersion.
- Existing computed property keyAccountsForBrain remains: BrainLaunch.brainKeyAccounts(provider: provider, liveProvider: LiveProviders.forApp(liveProvider)).

## Concepts
- Swift
- Keychain caching
- macOS keychain ACL trust
- UserDefaults versioning
- brain restart

## Files
- `/Users/davec/Work/freefall/app/Sources/FreefallApp/AppState.swift`

_Importance: 6 · Confidence: 1_
