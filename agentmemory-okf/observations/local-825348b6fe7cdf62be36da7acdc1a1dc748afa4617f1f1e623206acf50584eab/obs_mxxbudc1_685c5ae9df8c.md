---
type: CommandRun
title: Freefall app config and binary hash inspection
description: Terminal command read ai.freefall.app defaults and shasum'd Freefall binaries
resource: agentmemory://observation/obs_mxxbudc1_685c5ae9df8c
tags: ["macOS defaults", "Freefall app", "Kilo provider", "binary integrity verification", "shasum", "commandrun"]
timestamp: 2026-12-21T13:45:03.745259+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the Freefall macOS app's persisted preferences and verified binary integrity via shasum across the installed application, a local build directory, and a user workspace copy. All three binaries share the identical SHA-256 hash, confirming they are the same build. The configuration shows the app runs in drive/screen capture mode using the Kilo provider with the kilo-auto/efficient model and English voice language.

## Facts
- Command completed in 655ms with exit code 0 and no error
- Defaults: captureMode=screen, mode=drive, model="kilo-auto/efficient", provider=Kilo, providerPickedForMe=0, speechModel="", voiceLanguage=en, voiceLocal=0
- Binary name: Freefall
- SHA-256 52d9bdc5489e191bed26a006f7fe4ef41c2a1d09 matches across all three binary paths
- Paths verified: /Applications/Freefall.app/Contents/MacOS/Freefall, app/build/Freefall.app/Contents/MacOS/Freefall, /Users/davec/Work/freefall/app/build/Freefall.app/Contents/MacOS/Freefall

## Concepts
- macOS defaults
- Freefall app
- Kilo provider
- binary integrity verification
- shasum

## Files
- `/Applications/Freefall.app/Contents/MacOS/Freefall`
- `app/build/Freefall.app/Contents/MacOS/Freefall`
- `/Users/davec/Work/freefall/app/build/Freefall.app/Contents/MacOS/Freefall`

_Importance: 5 · Confidence: 1_
