---
type: discovery
title: Extracted code signing entitlements for MakerLook.app
description: macOS codesign entitlement dump from /Applications/MakerLook.app
resource: agentmemory://observation/obs_mucwav3e_fb7a99d58b50
tags: ["macOS code signing entitlements", "app sandbox", "com.apple.security.app-sandbox", "discovery"]
timestamp: 2026-09-22T16:35:28.871821+00:00
source: agentmemory
session_id: 20260922_113321_8251bd
importance: 5
confidence: 1
---
# Summary

Ran codesign to dump the entitlements plist of MakerLook.app. The app is signed by team 2NF7226F45 with bundle identifier 2NF7226F45.com.atomicgeese.makerlook, runs under app sandbox, and has the user-selected read-only files entitlement.

## Facts
- Application identifier: 2NF7226F45.com.atomicgeese.makerlook
- Developer team identifier: 2NF7226F45
- App sandbox is enabled: com.apple.security.app-sandbox=true
- User-selected read-only file access entitlement is present
- Command exited with code 0, entitlements successfully extracted

## Concepts
- macOS code signing entitlements
- app sandbox
- com.apple.security.app-sandbox

## Files
- `/Applications/MakerLook.app`

_Importance: 5 · Confidence: 1_
