---
type: CommandRun
title: Verify build artifacts in DerivedData
description: Checking existence of .app bundle and PlugIns content
resource: agentmemory://observation/obs_mw9ptia3_62d47f8c22e6
tags: ["Xcode build artifacts", "Quick Look extensions", "appex bundle", "DerivedData", "commandrun"]
timestamp: 2026-11-09T20:30:07.561364+00:00
source: agentmemory
session_id: local-e9faad17b851415562080c7ac786bbf23870d766696441da958c3ce6b4883667
importance: 4
confidence: 1
---
# Summary

The command verifies that the Xcode build produced the expected application bundle and that the required Quick Look extensions (.appex) are present in the PlugIns folder. This confirms the build is successful and the artifacts are correctly structured for installation.

## Facts
- Build directory: ~/Library/Developer/Xcode/DerivedData/DXFQuickLook/Build/Products/Release
- Target app 'CAD Quick Look.app' exists
- PlugIns directory contains 'DXFPreview.appex' and 'DXFThumbnail.appex'

## Concepts
- Xcode build artifacts
- Quick Look extensions
- appex bundle
- DerivedData

## Files
- `~/Library/Developer/Xcode/DerivedData/DXFQuickLook/Build/Products/Release/CAD Quick Look.app`
- `~/Library/Developer/Xcode/DerivedData/DXFQuickLook/Build/Products/Release/CAD Quick Look.app/Contents/PlugIns/DXFPreview.appex`
- `~/Library/Developer/Xcode/DerivedData/DXFQuickLook/Build/Products/Release/CAD Quick Look.app/Contents/PlugIns/DXFThumbnail.appex`

_Importance: 4 · Confidence: 1_
