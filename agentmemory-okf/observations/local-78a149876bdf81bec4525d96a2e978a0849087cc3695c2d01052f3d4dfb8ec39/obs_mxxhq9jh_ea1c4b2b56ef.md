---
type: file_edit
title: Add signature-based Keychain ACL for rebuild-safe trust
description: KeychainStore Swift enum edit adding SecAccess trusted-application ACL plus retrust and probe logic
resource: agentmemory://observation/obs_mxxhq9jh_ea1c4b2b56ef
tags: ["Swift", "Keychain", "SecAccess", "SecTrustedApplicationCreateFromPath", "code signing identity vs cdhash", "Keychain migration and trust version", "file_edit"]
timestamp: 2026-12-21T16:29:49.901210+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 8
confidence: 1
---
# Summary

The edit enhances KeychainStore so saved keys are protected by a signature-based access control list instead of being tied to one build's cdhash. This addresses repeated Keychain prompts after rebuilds, with a runtime probe and one-shot retrust path to migrate existing items.

## Facts
- KeychainStore.service now reads env var FREEFALL_KEYCHAIN_SERVICE with default "ai.freefall.app".
- Added public static let trustVersion = 1, documented as bumping when item trust changes so the app rewrites saved keys once (AppState retrustKeysOnce).
- New signatureAccess() creates a SecAccess via SecTrustedApplicationCreateFromPath(nil, &app) and SecAccessCreate(service as CFString, [app] as CFArray, &access), trusting the app by signing identity rather than a single build cdhash; returns nil if unsupported.
- New add(_ value:, account:) tries inserting with the signature ACL and falls back to a plain item with kSecAttrAccessibleWhenUnlocked.
- save uses KeychainWrite.save with update (SecItemUpdate) and insert (add) closures.
- New retrust(_ value:, account:) deletes the existing item and re-adds it with the signature ACL only after canTrustItems() confirms the ACL route works; comment notes a rewrite can never lose a key.
- New canTrustItems() probes with throwaway account "acl-probe", attempts SecItemAdd with the ACL, then deletes the probe item to clean up.

## Concepts
- Swift
- Keychain
- SecAccess
- SecTrustedApplicationCreateFromPath
- code signing identity vs cdhash
- Keychain migration and trust version

_Importance: 8 · Confidence: 1_
