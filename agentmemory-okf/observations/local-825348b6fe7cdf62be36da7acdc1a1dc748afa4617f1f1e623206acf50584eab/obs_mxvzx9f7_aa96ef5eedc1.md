---
type: CommandRun
title: NSStatusItem usage found in FreefallApp main.swift
description: Searched Swift sources for menu bar item references and checked Info.plist for LSUIElement
resource: agentmemory://observation/obs_mxvzx9f7_aa96ef5eedc1
tags: ["NSStatusItem", "macOS menu bar app", "LSUIElement", "Swift", "commandrun"]
timestamp: 2026-12-20T15:23:37.075973+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

A terminal grep searched for NSStatusItem, statusItem, MenuBarExtra, and LSUIElement across Swift sources and Info.plist. It found that FreefallApp/main.swift implements a macOS menu bar item using NSStatusBar and NSStatusItem, and the built app's Info.plist marks it as a background element (LSUIElement: true) with bundle identifier ai.freefall.app. This confirms the app runs as a menu bar-only application without a dock icon.

## Facts
- NSStatusItem is used extensively in /Users/davec/Work/freefall/app/Sources/FreefallApp/main.swift (lines 23, 79, 85, 158, 198, 212, 332, 338, 344, 353)
- Info.plist at /Users/davec/Work/freefall/app/build/Freefall.app/Contents/Info.plist has LSUIElement set to true
- CFBundleIdentifier is ai.freefall.app
- Command exited with code 0, no errors
- Command was run from /Users/davec/Work/freefall/app/Sources/FreefallClient

## Concepts
- NSStatusItem
- macOS menu bar app
- LSUIElement
- Swift

## Files
- `/Users/davec/Work/freefall/app/Sources/FreefallApp/main.swift`
- `/Users/davec/Work/freefall/app/build/Freefall.app/Contents/Info.plist`

_Importance: 5 · Confidence: 1_
