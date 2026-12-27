---
type: CommandRun
title: Inspected Freefall.app code signing and entitlements
description: Ran codesign -dv and codesign -d --entitlements on /Applications/Freefall.app
resource: agentmemory://observation/obs_mxxrsts5_2cce3175ca50
tags: ["macOS code signing", "codesign entitlements", "app sandbox", "macOS security inspection", "commandrun"]
timestamp: 2026-12-21T21:11:45.605776+00:00
source: agentmemory
session_id: local-bf35ba2057fb3b688515c5222eff2989cc2efae4bdcd7dcb3401fec94ab9394f
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the code signing signature and entitlements of Freefall.app. The app is signed by David Carlton under Developer ID, runs without app sandbox, and has entitlements for Apple Events automation and audio input access, indicating elevated privileges on macOS.

## Facts
- App path: /Applications/Freefall.app
- Bundle identifier: ai.freefall.app
- Format: Mach-O thin (arm64)
- Signed by: Developer ID Application: David Carlton (BG856GB4D8)
- Code signature hash (sha256): cf5aa32f9adb3945b0196da0db04d448a7af9e8a5470a756443fd2985cfba33a
- com.apple.security.app-sandbox: false (disabled)
- com.apple.security.automation.apple-events: true (enabled)
- com.apple.security.device.audio-input: true (enabled)
- Command exit code: 0, no errors

## Concepts
- macOS code signing
- codesign entitlements
- app sandbox
- macOS security inspection

## Files
- `/Applications/Freefall.app`

_Importance: 5 · Confidence: 1_
