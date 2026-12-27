---
type: CommandRun
title: Terminal search found accessibility permission handling in Freefall client
description: Ran ls on ~/Library/Logs and grep for needsAccessibility in ~/Work/freefall Swift sources
resource: agentmemory://observation/obs_mxxrzrmc_6ff0d94cffef
tags: ["macOS Accessibility permissions", "Swift static error constants", "画面キャプチャ権限処理", "commandrun"]
timestamp: 2026-12-21T21:17:09.396472+00:00
source: agentmemory
session_id: local-bf35ba2057fb3b688515c5222eff2989cc2efae4bdcd7dcb3401fec94ab9394f
importance: 5
confidence: 1
---
# Summary

A terminal command inspected log directories and searched the Freefall Swift codebase for needsAccessibility references. It found the accessibility permission constant defined in Capture.swift, its use in error handling for .noAccess, and a matching check in ClientSession.swift, indicating how the app handles missing macOS Accessibility permissions for screen capture.

## Facts
- Command exited 0 with no error; duration 209ms
- Directory ~/Library/Logs/Freefall exists
- Capture.swift:487 defines public static let needsAccessibility with an accessibility permission message string
- Capture.swift:510 triggers onError?(Self.needsAccessibility) when why == .noAccess
- ClientSession.swift:428 checks if e == ScreenCapturer.needsAccessibility

## Concepts
- macOS Accessibility permissions
- Swift static error constants
- 画面キャプチャ権限処理

## Files
- `~/Library/Logs/Freefall`
- `app/Sources/FreefallClient/Capture.swift`
- `app/Sources/FreefallClient/ClientSession.swift`

_Importance: 5 · Confidence: 1_
