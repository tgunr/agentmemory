---
type: CommandRun
title: Inspected MakerLook app extension Info.plist files
description: Terminal command listing PlugIns files and displaying plist contents for Preview and Thumbnail extensions
resource: agentmemory://observation/obs_muh33tok_cf7656c7b231
tags: ["macOS app extensions", "Quick Look", "Info.plist", "3D file format support", "XPC service", "commandrun"]
timestamp: 2026-09-25T14:57:02.465138+00:00
source: agentmemory
session_id: 20260925_095139_830bf9
importance: 4
confidence: 1
---
# Summary

A terminal command enumerated files in the MakerLook.app PlugIns directory and printed the Info.plist for both Quick Look extensions. The output reveals both MakerLook Preview and MakerLook Thumbnail are packaged as XPC app extensions supporting 3D file formats, built with Xcode 27 on macOS 27, version 1.1.3 by Atomic Geese LLC.

## Facts
- Found two app extensions: MakerLookPreview.appex and MakerLookThumbnail.appex under /Applications/MakerLook.app/Contents/PlugIns
- Both extensions are Quick Look preview extensions with NSExtensionPointIdentifier: com.apple.quicklook.preview
- Both have CFBundleShortVersionString 1.1.3 and CFBundleVersion 26, built with Xcode 27.0 (DTXcodeBuild 27A266a), macOS 27.0 SDK
- MakerLookPreview bundle identifier: com.atomicgeese.makerlook.Preview, principal class: MakerLookPreview.PreviewViewController
- MakerLookThumbnail bundle identifier: com.atomicgeese.makerlook.Thumbnail
- Supported content types include public.3mf, public.standard-tesselated-geometry-format, public.geometry-definition-format, com.atomicgeese.dxf, com.atomicgeese.asc, com.atomicgeese.ply, com.atomicgeese.xcs, com.makeblock.xtool-studio.xcs, com.atomicgeese.xs, com.makeblock.xtool-studio.xs
- Copyright © 2026 Atomic Geese LLC, LSMinimumSystemVersion 15.6, package type XPC!

## Concepts
- macOS app extensions
- Quick Look
- Info.plist
- 3D file format support
- XPC service

## Files
- `/Applications/MakerLook.app/Contents/PlugIns/MakerLookPreview.appex/Contents/Info.plist`
- `/Applications/MakerLook.app/Contents/PlugIns/MakerLookThumbnail.appex/Contents/Info.plist`

_Importance: 4 · Confidence: 1_
