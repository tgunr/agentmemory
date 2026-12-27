---
type: CommandRun
title: Grep for OpenAI key and Settings > Models references in Swift sources
description: Searched app/Sources in /Users/davec/Work/freefall for key-related strings
resource: agentmemory://observation/obs_mxw2sgjr_37b631a4bedd
tags: ["API key management", "Settings > Models UI", "Keychain storage", "OpenAI key", "Swift macOS app", "commandrun"]
timestamp: 2026-12-20T16:43:51.879272+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

A terminal grep searched the Freefall macOS app's Swift sources for references to OpenAI keys and the Settings > Models UI. The results confirm the app requires an OpenAI key for cloud voice and certain models, stores keys in the login Keychain, and routes users to Settings > Models to add or re-enter keys. This surfaces the key-management and onboarding flow architecture across the codebase.

## Facts
- Command: grep -rn "Settings > Models\|needs an\|needs a key\|Add an OpenAI\|OpenAI key" app/Sources --include=*.swift | head -20
- Exit code 0, no error, duration 580ms
- AppState.swift:728 returns "(p.name) needs a key. Paste it in Settings > Models."
- SettingsView.swift:235 notes keys stay in login Keychain and OpenAI key is used for voice
- ModelChoice.swift:43 says model "needs a key before it can work"
- References span 12 Swift files including Speech.swift, BrainLaunch.swift, Disclosure.swift, CompanionNotice.swift

## Concepts
- API key management
- Settings > Models UI
- Keychain storage
- OpenAI key
- Swift macOS app

## Files
- `app/Sources/FreefallApp/AppState.swift`
- `app/Sources/FreefallApp/SettingsView.swift`
- `app/Sources/FreefallApp/ModelChoice.swift`
- `app/Sources/FreefallClient/Speech.swift`
- `app/Sources/FreefallCore/BrainLaunch.swift`

_Importance: 5 · Confidence: 1_
