---
type: FileRead
title: Read project.yml for DXFQuickLook macOS app
description: Project configuration defining host app and two Quick Look extensions
resource: agentmemory://observation/obs_mua0c83l_07e86d4acdbd
tags: ["Xcode project configuration", "macOS app extensions", "Quick Look thumbnail/preview extensions", "UTI declarations", "Ad-hoc code signing", "fileread"]
timestamp: 2026-09-20T16:05:12.318819+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 3
confidence: 1
---
# Summary

Read project.yml to understand the Xcode project structure. The file defines a macOS Quick Look plugin suite for AutoCAD DXF files, consisting of a host app that declares the .dxf UTI and two embedded app extensions for thumbnail and preview generation. Ad-hoc signing is configured so quicklookd can load extensions locally without a paid Developer ID team.

## Facts
- Project name: DXFQuickLook, bundle ID prefix: com.davec, macOS deployment target 14.0
- Swift version 5.0, marketing version 0.1.0, ad-hoc manual code signing configured
- Three targets: DXFQuickLook (host application), DXFThumbnail (thumbnail app-extension), DXFPreview (preview app-extension)
- Host app declares UTI com.autodesk.dxf for .dxf files and depends on both extensions with embed: true
- Extensions share the Shared sources directory and declare Quick Look supported content types

## Concepts
- Xcode project configuration
- macOS app extensions
- Quick Look thumbnail/preview extensions
- UTI declarations
- Ad-hoc code signing

## Files
- `project.yml`

_Importance: 3 · Confidence: 1_
