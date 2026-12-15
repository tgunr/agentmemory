---
type: CommandRun
title: Inspect MakerLook Info.plist
description: Reading application metadata via plutil
resource: agentmemory://observation/obs_mucwc40t_6e562ab39618
tags: ["macOS Info.plist", "CFBundleDocumentTypes", "URL Schemes", "3D file formats", "commandrun"]
timestamp: 2026-09-22T16:36:27.100408+00:00
source: agentmemory
session_id: 20260922_113321_8251bd
importance: 3
confidence: 1
---
# Summary

The command parsed the Info.plist of the MakerLook application to identify its bundle identifier, supported 3D file formats, and minimum OS requirements. This provides essential context regarding the app's capabilities and integration points.

## Facts
- Bundle Identifier: com.atomicgeese.makerlook
- Version: 1.1.2 (Build 25)
- Supported File Types: 3mf, stl, obj, dxf, asc, ply, xcs, xs
- URL Scheme: makerlook
- Minimum System Version: 15.6
- Category: public.app-category.graphics-design

## Concepts
- macOS Info.plist
- CFBundleDocumentTypes
- URL Schemes
- 3D file formats

## Files
- `/Applications/MakerLook.app/Contents/Info.plist`

_Importance: 3 · Confidence: 1_
