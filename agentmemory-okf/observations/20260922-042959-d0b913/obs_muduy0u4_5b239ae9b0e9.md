---
type: CommandRun
title: Inspected macOS code signing identity of OpenWarp.app
description: Ran codesign -dv to extract signing details from /Applications/OpenWarp.app
resource: agentmemory://observation/obs_muduy0u4_5b239ae9b0e9
tags: ["macOS code signing", "codesign", "TeamIdentifier", "CodeDirectory", "commandrun"]
timestamp: 2026-09-23T08:45:16.345962+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 4
confidence: 1
---
# Summary

Ran codesign -dv against OpenWarp.app and filtered for identifier, authority, and flags. The app is signed by team BG856GB4D8 with bundle identifier dev.openwarp.OpenWarp, and its CodeDirectory uses runtime flag 0x10000 with embedded hashes. This confirms the application's code signing identity and signing metadata.

## Facts
- Application path: /Applications/OpenWarp.app
- Bundle identifier: dev.openwarp.OpenWarp
- Team identifier: BG856GB4D8
- CodeDirectory version: 20500, size: 659489 bytes
- CodeDirectory flags: 0x10000 (runtime)
- Hash count: 20598+7, location: embedded
- Command exit code: 0, no error

## Concepts
- macOS code signing
- codesign
- TeamIdentifier
- CodeDirectory

## Files
- `/Applications/OpenWarp.app`

_Importance: 4 · Confidence: 1_
