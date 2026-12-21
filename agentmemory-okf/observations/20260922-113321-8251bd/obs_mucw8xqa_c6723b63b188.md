---
type: discovery
title: Inspected MakerLookThumbnail Quick Look extension Info.plist
description: Ran plutil on /Applications/MakerLook.app/Contents/PlugIns/MakerLookThumbnail.appex/Contents/Info.plist
resource: agentmemory://observation/obs_mucw8xqa_c6723b63b188
tags: ["Quick Look thumbnail extension", "Uniform Type Identifiers (UTI)", "Info.plist inspection", "NSExtensionPointIdentifier", "discovery"]
timestamp: 2026-09-22T16:33:58.974492+00:00
source: agentmemory
session_id: 20260922_113321_8251bd
importance: 5
confidence: 1
---
# Summary

Read the Info.plist of the MakerLookThumbnail app extension to discover it is a macOS Quick Look thumbnail provider for 3D and vector file formats, including xTool Studio project files. This reveals the app's supported file types and extension architecture.

## Facts
- Bundle identifier: com.atomicgeese.makerlook.Thumbnail
- Extension point: com.apple.quicklook.thumbnail; principal class: MakerLookThumbnail.ThumbnailProvider
- Version 1.1.2 (build 25), Xcode 2660 / DTXcodeBuild 17F113, macOS SDK 26.5
- Supported Quick Look content types include public.3mf, geometry formats, com.atomicgeese.dxf, com.atomicgeese.asc, com.atomicgeese.ply, com.atomicgeese.xcs, com.atomicgeese.xs, and Makeblock/xTool Studio xcs/xs
- UTImportedTypeDeclarations declare 3MF, DXF, ASC, PLY, and xTool Studio project UTIs with filename extensions and MIME types
- Copyright © 2026 Atomic Geese LLC; LSMinimumSystemVersion 15.6

## Concepts
- Quick Look thumbnail extension
- Uniform Type Identifiers (UTI)
- Info.plist inspection
- NSExtensionPointIdentifier

## Files
- `/Applications/MakerLook.app/Contents/PlugIns/MakerLookThumbnail.appex/Contents/Info.plist`

_Importance: 5 · Confidence: 1_
