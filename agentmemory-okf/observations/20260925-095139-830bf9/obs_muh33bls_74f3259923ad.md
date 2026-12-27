---
type: CommandRun
title: Inspected MakerLook.app Info.plist metadata
description: Ran plutil and find commands on macOS app bundle
resource: agentmemory://observation/obs_muh33bls_74f3259923ad
tags: ["macOS app bundle", "Info.plist", "plutil", "UTI (Uniform Type Identifiers)", "CFBundleURLSchemes", "commandrun"]
timestamp: 2026-09-25T14:56:39.036682+00:00
source: agentmemory
session_id: 20260925_095139_830bf9
importance: 3
confidence: 1
---
# Summary

Inspected the MakerLook macOS application bundle's Info.plist using plutil and searched for additional plist files in its PlugIns directory. The output reveals it is a 3D file viewer application supporting formats like STL, OBJ, 3MF, DXF, PLY, and xTool Studio project files, with a custom makerlook URL scheme for inter-app communication.

## Facts
- App bundle located at /Applications/MakerLook.app
- Bundle identifier: com.atomicgeese.makerlook
- App name: MakerLook, version 1.1.3 (build 26)
- Developer: Atomic Geese LLC, copyright 2026
- Registered URL scheme: makerlook (Editor role)
- Supported document types: 3mf, stl, obj, dxf, asc, ply, xcs, xs (all Viewer role, Alternate rank)
- Minimum system version: macOS 15.6, built with Xcode 27.0 on macOS 27.0
- App category: public.app-category.graphics-design
- Executable: MakerLook, icon: AppIcons

## Concepts
- macOS app bundle
- Info.plist
- plutil
- UTI (Uniform Type Identifiers)
- CFBundleURLSchemes

## Files
- `/Applications/MakerLook.app/Contents/Info.plist`

_Importance: 3 · Confidence: 1_
