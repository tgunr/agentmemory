---
type: FileRead
title: Viewed SettingsView.swift lines 200-260
description: Settings UI: API keys section and privacy/capture mode controls
resource: agentmemory://observation/obs_mxw4n72h_e916ef3f5f80
tags: ["SwiftUI settings UI", "Keychain storage", "capture mode privacy", "fileread"]
timestamp: 2026-12-20T17:35:45.545547+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 2
confidence: 1
---
# Summary

Inspected a slice of SettingsView.swift covering the models/API-keys UI and the start of the privacy section. The code manages Keychain-backed API keys per account and capture-mode privacy settings. No changes were made.

## Facts
- File: /Users/davec/Work/freefall/app/Sources/FreefallApp/SettingsView.swift
- Lines 200-260 show `models` view (Form with brainSection and API keys section) and `safety`/`privacy` views
- API keys section uses KeychainStore, KeychainDraft, BrainLaunch.keyAccounts; supports saving/replacing keys per account
- Privacy section has Picker for captureMode (.screen vs .app) and privateApp selection, with explanatory text about data leaving Mac
- Command exited 0, no error; output truncated

## Concepts
- SwiftUI settings UI
- Keychain storage
- capture mode privacy

## Files
- `app/Sources/FreefallApp/SettingsView.swift`

_Importance: 2 · Confidence: 1_
