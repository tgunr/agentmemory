---
type: discovery
title: Inspect QuickLook Extension Info.plist
description: Examining metadata for MakerLook Preview and Thumbnail app extensions
resource: agentmemory://observation/obs_muh4a3cr_7f4ed7b382f9
tags: ["QuickLook extension", "NSExtensionPointIdentifier", "UTType (Uniform Type Identifiers)", "macOS App Extension", "discovery"]
timestamp: 2026-09-25T15:29:54.551637+00:00
source: agentmemory
session_id: 20260925_095139_830bf9
importance: 4
confidence: 1
---
# Summary

The user inspected the Info.plist files for the MakerLook QuickLook extensions to identify supported file types and principal classes. This reveals the specific geometry and CAD formats the app handles via QuickLook.

## Facts
- MakerLook Preview identifier: com.atomicgeese.makerlook.Preview
- MakerLook Thumbnail identifier: com.atomicgeese.makerlook.Thumbnail
- Supported content types include public.3mf, com.atomicgeese.dxf, com.atomicgeese.asc, com.atomicgeese.ply, and xTool studio formats (xcs, xs)
- Preview principal class: MakerLookPreview.PreviewViewController
- Thumbnail principal class: MakerLookThumbnail.ThumbnailProvider
- Minimum system version: 15.6

## Concepts
- QuickLook extension
- NSExtensionPointIdentifier
- UTType (Uniform Type Identifiers)
- macOS App Extension

## Files
- `/Applications/MakerLook.app/Contents/PlugIns/MakerLookPreview.appex/Contents/Info.plist`
- `/Applications/MakerLook.app/Contents/PlugIns/MakerLookThumbnail.appex/Contents/Info.plist`

_Importance: 4 · Confidence: 1_
