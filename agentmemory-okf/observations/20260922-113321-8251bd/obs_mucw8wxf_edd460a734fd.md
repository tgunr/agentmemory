---
type: CommandRun
title: Inspected MakerLook Preview Quick Look extension Info.plist
description: Ran plutil on MakerLookPreview.appex/Contents/Info.plist
resource: agentmemory://observation/obs_mucw8wxf_edd460a734fd
tags: ["Quick Look extension", "Info.plist inspection", "Uniform Type Identifiers (UTI)", "NSExtension", "commandrun"]
timestamp: 2026-09-22T16:33:57.936951+00:00
source: agentmemory
session_id: 20260922_113321_8251bd
importance: 5
confidence: 1
---
# Summary

Ran plutil to print the Info.plist of the MakerLook Preview Quick Look app extension inside MakerLook.app. The output reveals it is a macOS Quick Look preview extension (NSExtensionPointIdentifier: com.apple.quicklook.preview) that supports 3D and vector file types such as 3MF, STL, DXF, ASC, PLY, and xTool Studio project files, with custom UTI declarations imported by the bundle.

## Facts
- Bundle identifier: com.atomicgeese.makerlook.Preview
- Display name: Maker Look Preview; executable: MakerLookPreview; package type: XPC!
- Short version: 1.1.2; bundle version: 25; minimum system version: 15.6
- Extension point: com.apple.quicklook.preview; principal class: MakerLookPreview.PreviewViewController
- Supported QL content types include public.3mf, public.standard-tesselated-geometry-format, com.atomicgeese.dxf, com.atomicgeese.asc, com.atomicgeese.ply, com.atomicgeese.xcs, com.atomicgeese.xs, and Makeblock xTool Studio types
- UTImportedTypeDeclarations cover 3MF, DXF, ASC, PLY, and xcs UTIs
- Built with Xcode 2660 (build 17F113) against macOS 26.5 SDK; copyright Atomic Geese LLC 2026

## Concepts
- Quick Look extension
- Info.plist inspection
- Uniform Type Identifiers (UTI)
- NSExtension

## Files
- `/Applications/MakerLook.app/Contents/PlugIns/MakerLookPreview.appex/Contents/Info.plist`

_Importance: 5 · Confidence: 1_
