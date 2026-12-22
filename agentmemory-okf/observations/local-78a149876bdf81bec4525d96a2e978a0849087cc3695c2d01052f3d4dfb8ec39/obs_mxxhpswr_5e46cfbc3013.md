---
type: FileRead
title: Read FreefallClient KeychainWrite.swift keychain helper
description: Inspecting the KeychainStore API used by FreefallClient for API key storage
resource: agentmemory://observation/obs_mxxhpswr_5e46cfbc3013
tags: ["Keychain generic password storage", "SecItemUpdate and SecItemAdd upsert pattern", "Swift keychain API", "testable secrets via environment variable", "fileread"]
timestamp: 2026-12-21T16:29:28.347340+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 6
confidence: 1
---
# Summary

Reading KeychainWrite.swift exposed the FreefallClient keychain wrapper used to store API keys as generic passwords. The design implements an update-or-insert save pattern and keeps secret values out of files and UI, with the keychain service name configurable for tests.

## Facts
- KeychainWrite.save(update:insert:) returns Bool: it runs the update closure first; if the status equals errSecItemNotFound it returns whether insert succeeded, otherwise it returns whether the update succeeded.
- KeychainStore stores generic passwords under service "ai.freefall.app", defaulting to that value unless the FREEFALL_KEYCHAIN_SERVICE environment variable is set (used to point tests at a throwaway service); account is the env var / API key name and accessibility is kSecAttrAccessibleWhenUnlocked.
- KeychainStore provides save, read (returns String? using SecItemCopyMatching with kSecReturnData and kSecMatchLimitOne), has, delete, and accounts (lists account names only, never values).
- API keys are never written to files and never read back into the UI; read is only for handing the key to the brain process the app starts.

## Concepts
- Keychain generic password storage
- SecItemUpdate and SecItemAdd upsert pattern
- Swift keychain API
- testable secrets via environment variable

## Files
- `/Users/davec/Work/freefall/app/Sources/FreefallClient/KeychainWrite.swift`

_Importance: 6 · Confidence: 1_
