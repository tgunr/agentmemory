---
type: CommandRun
title: Found MakerLook app extensions under Contents/PlugIns
description: Listed PlugIns directory of /Applications/MakerLook.app
resource: agentmemory://observation/obs_mucw8qxr_b6978922ff6a
tags: ["macOS app extensions (.appex)", "App bundle PlugIns directory", "Finder preview and thumbnail extensions", "commandrun"]
timestamp: 2026-09-22T16:33:50.171238+00:00
source: agentmemory
session_id: 20260922_113321_8251bd
importance: 5
confidence: 1
---
# Summary

Ran a find command to locate extension-like directories inside the MakerLook.app bundle. The search returned only Contents/PlugIns, which holds two app extensions: MakerLookPreview.appex and MakerLookThumbnail.appex. This indicates the app provides preview and thumbnail extensions, likely for Finder/Quick Look integration.

## Facts
- Command searched /Applications/MakerLook.app/Contents maxdepth 4 for PlugIns, Extensions, Frameworks, XPCServices
- Only PlugIns directory was found and listed
- PlugIns contains two app extensions: MakerLookPreview.appex and MakerLookThumbnail.appex
- Both .appex bundles owned by root:wheel, dated Sep 22 03:31
- No Extensions, Frameworks, or XPCServices directories were present at that depth

## Concepts
- macOS app extensions (.appex)
- App bundle PlugIns directory
- Finder preview and thumbnail extensions

## Files
- `/Applications/MakerLook.app/Contents/PlugIns`
- `/Applications/MakerLook.app/Contents/PlugIns/MakerLookPreview.appex`
- `/Applications/MakerLook.app/Contents/PlugIns/MakerLookThumbnail.appex`

_Importance: 5 · Confidence: 1_
