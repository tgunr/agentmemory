---
type: CommandRun
title: Inspect code signing entitlements of MakerLookPreview app extension
description: ran codesign -d --entitlements on /Applications/MakerLook.app/Contents/PlugIns/MakerLookPreview.appex
resource: agentmemory://observation/obs_mucwaw27_478b15907f8f
tags: ["code signing entitlements", "macOS app extension", "app sandbox", "commandrun"]
timestamp: 2026-09-22T16:35:30.123691+00:00
source: agentmemory
session_id: 20260922_113321_8251bd
importance: 4
confidence: 1
---
# Summary

Ran codesign to dump the entitlements plist of the MakerLookPreview app extension (.appex). The output confirms the extension is sandboxed with user-selected read-only file access and belongs to team 2NF7226F45 with bundle ID 2NF7226F45.com.atomicgeese.makerlook.Preview.

## Facts
- Target extension path: /Applications/MakerLook.app/Contents/PlugIns/MakerLookPreview.appex
- Application identifier: 2NF7226F45.com.atomicgeese.makerlook.Preview
- Team identifier: 2NF7226F45
- com.apple.security.app-sandbox is enabled (true)
- com.apple.security.files.user-selected.read-only is enabled (true)
- Keychain access group: 2NF7226F45.com.atomicgeese.makerlook
- Command exit code was 0

## Concepts
- code signing entitlements
- macOS app extension
- app sandbox

## Files
- `/Applications/MakerLook.app/Contents/PlugIns/MakerLookPreview.appex`

_Importance: 4 · Confidence: 1_
