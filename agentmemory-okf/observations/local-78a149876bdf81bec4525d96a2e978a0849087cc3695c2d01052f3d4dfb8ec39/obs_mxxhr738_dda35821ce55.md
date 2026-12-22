---
type: CommandRun
title: Freefall Swift build failure
description: Post-tool call for make app in the Freefall project
resource: agentmemory://observation/obs_mxxhr738_dda35821ce55
tags: ["Swift build failure", "macOS Keychain", "SecKeychain deprecation", "SwiftUI onChange deprecation", "commandrun"]
timestamp: 2026-12-21T16:30:33.380038+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 5
confidence: 1
---
# Summary

The make app build surfaced a Swift compilation error in KeychainWrite.swift plus several deprecated API warnings. The closure return type error blocks the build, while the Keychain and SwiftUI deprecations indicate needed migration work.

## Facts
- Running make app in /Users/davec/Work/freefall produced a SwiftCompile normal arm64 failure with a nonzero exit code; the tool reported status ok and exit_code 0 despite the build failing.
- /Users/davec/Work/freefall/app/Sources/FreefallClient/KeychainWrite.swift lines 36 and 38 warn that SecTrustedApplicationCreateFromPath and SecAccessCreate were deprecated in macOS 10.10 because SecKeychain is deprecated.
- /Users/davec/Work/freefall/app/Sources/FreefallClient/KeychainWrite.swift line 61 has a compile error: cannot convert value of type Bool to closure result type OSStatus (aka Int32).
- /Users/davec/Work/freefall/app/Sources/FreefallClient/UI/DrawLayer.swift line 211 warns that onChange(of:perform:) was deprecated in macOS 14.0 and should be replaced with onChange using a two or zero parameter action closure.

## Concepts
- Swift build failure
- macOS Keychain
- SecKeychain deprecation
- SwiftUI onChange deprecation

## Files
- `/Users/davec/Work/freefall/app/Sources/FreefallClient/KeychainWrite.swift`
- `/Users/davec/Work/freefall/app/Sources/FreefallClient/UI/DrawLayer.swift`

_Importance: 5 · Confidence: 1_
