---
type: CommandRun
title: Inspect entitlements of MakerLook preview and thumbnail app extensions
description: codesign -d --entitlements on two appex bundles in /Applications/MakerLook.app
resource: agentmemory://observation/obs_muh4ejv2_a060d93d60db
tags: ["macOS entitlements", "codesign", "app extension (.appex)", "App Sandbox", "keychain access groups", "Quick Look preview and thumbnail extensions", "commandrun"]
timestamp: 2026-09-25T15:33:22.571786+00:00
source: agentmemory
session_id: 20260925_095139_830bf9
importance: 4
confidence: 1
---
# Summary

Inspected the code-signing entitlements of the two Quick Look-style extensions inside /Applications/MakerLook.app. Both appex bundles are sandboxed with read-only access to user-selected files and share the parent app's keychain access group, indicating they are signed for beta distribution under the same team and app identifier prefix.

## Facts
- MakerLookPreview.appex executable: /Applications/MakerLook.app/Contents/PlugIns/MakerLookPreview.appex/Contents/MacOS/MakerLookPreview
- MakerLookThumbnail.appex executable: /Applications/MakerLook.app/Contents/PlugIns/MakerLookThumbnail.appex/Contents/MacOS/MakerLookThumbnail
- Both extensions have beta-reports-active = true
- Preview application identifier: 2NF7226F45.com.atomicgeese.makerlook.Preview; Thumbnail: 2NF7226F45.com.atomicgeese.makerlook.Thumbnail
- Both share team identifier 2NF7226F45
- Both have com.apple.security.app-sandbox = true
- Both have com.apple.security.files.user-selected.read-only = true
- Both have keychain-access-groups containing 2NF7226F45.com.atomicgeese.makerlook
- Command exited with code 0

## Concepts
- macOS entitlements
- codesign
- app extension (.appex)
- App Sandbox
- keychain access groups
- Quick Look preview and thumbnail extensions

## Files
- `/Applications/MakerLook.app/Contents/PlugIns/MakerLookPreview.appex`
- `/Applications/MakerLook.app/Contents/PlugIns/MakerLookThumbnail.appex`
- `/Applications/MakerLook.app/Contents/PlugIns/MakerLookPreview.appex/Contents/MacOS/MakerLookPreview`
- `/Applications/MakerLook.app/Contents/PlugIns/MakerLookThumbnail.appex/Contents/MacOS/MakerLookThumbnail`

_Importance: 4 · Confidence: 1_
