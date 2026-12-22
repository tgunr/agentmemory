---
type: CommandRun
title: Inspect Freefall.app bundle identity and version
description: Ran codesign and PlistBuddy checks against installed and dev builds
resource: agentmemory://observation/obs_mxxrsqbq_ae2406b59ef5
tags: ["macOS app bundle", "CFBundleIdentifier", "codesign", "PlistBuddy", "commandrun"]
timestamp: 2026-12-21T21:11:41.126991+00:00
source: agentmemory
session_id: local-bf35ba2057fb3b688515c5222eff2989cc2efae4bdcd7dcb3401fec94ab9394f
importance: 4
confidence: 1
---
# Summary

A terminal command inspected the installed Freefall.app to confirm its bundle identifier, version string, and MacOS binary, while also checking a parallel development build copy. The codesign identity fields produced no output, suggesting the app may not carry the expected signing metadata. This matters for verifying which build variant is installed and its release version.

## Facts
- CFBundleIdentifier: ai.freefall.app
- CFBundleShortVersionString: 0.3.0
- Dev build at ~/Work/freefall/app/build/Freefall.app/Contents/Info.plist also reports ai.freefall.app
- /Applications/Freefall.app/Contents/MacOS/Freefall binary is 10,385,680 bytes
- codesign verbose grep for Identifier/Authority/TeamIdentifier/Signature/flags returned no visible output
- Command exit code was 0 with no error

## Concepts
- macOS app bundle
- CFBundleIdentifier
- codesign
- PlistBuddy

## Files
- `/Applications/Freefall.app/Contents/Info.plist`
- `/Applications/Freefall.app/Contents/MacOS/Freefall`
- `~/Work/freefall/app/build/Freefall.app/Contents/Info.plist`

_Importance: 4 · Confidence: 1_
