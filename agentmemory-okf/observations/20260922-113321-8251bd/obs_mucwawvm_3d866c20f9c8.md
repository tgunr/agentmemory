---
type: CommandRun
title: Extracted entitlements from MakerLookThumbnail app extension
description: codesign inspection of /Applications/MakerLook.app/Contents/PlugIns/MakerLookThumbnail.appex
resource: agentmemory://observation/obs_mucwawvm_3d866c20f9c8
tags: ["codesign entitlements", "macOS app extension", "app sandbox", "keychain access groups", "commandrun"]
timestamp: 2026-09-22T16:35:31.182318+00:00
source: agentmemory
session_id: 20260922_113321_8251bd
importance: 4
confidence: 1
---
# Summary

A terminal command extracted the code signing entitlements plist from the MakerLookThumbnail macOS app extension. The extension is sandboxed with read-only access to user-selected files and shares a keychain access group with the parent app, revealing its security boundaries and inter-app data sharing capabilities.

## Facts
- Command used: codesign -d --entitlements :- on MakerLookThumbnail.appex, exit code 0
- Team identifier: 2NF7226F45
- Application identifier: 2NF7226F45.com.atomicgeese.makerlook.Thumbnail
- Entitlements include com.apple.security.app-sandbox (true), com.apple.security.files.user-selected.read-only (true)
- Keychain access group: 2NF7226F45.com.atomicgeese.makerlook

## Concepts
- codesign entitlements
- macOS app extension
- app sandbox
- keychain access groups

## Files
- `/Applications/MakerLook.app/Contents/PlugIns/MakerLookThumbnail.appex`

_Importance: 4 · Confidence: 1_
