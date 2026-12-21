---
type: CommandRun
title: otool lists dynamic library dependencies of MakerLookPreview app extension
description: Ran otool -L on /Applications/MakerLook.app/Contents/PlugIns/MakerLookPreview.appex/Contents/MacOS/MakerLookPreview
resource: agentmemory://observation/obs_mucwbp7i_2d7619afbca1
tags: ["macOS dynamic library linking", "otool", "Quick Look extension", "Swift runtime libraries", "commandrun"]
timestamp: 2026-09-22T16:36:07.897979+00:00
source: agentmemory
session_id: 20260922_113321_8251bd
importance: 4
confidence: 1
---
# Summary

Executed otool -L to inspect the dynamic library dependencies of the MakerLookPreview Quick Look app extension. The output confirms the extension links against core macOS frameworks (AppKit, Foundation, Quartz, etc.) and numerous Swift runtime libraries, indicating it is a Swift/SwiftUI-based preview plug-in. This information is relevant for understanding binary dependencies and linking behavior of the extension.

## Facts
- Binary architecture is x86_64
- Linked system frameworks include Quartz, Foundation, AppKit, CoreFoundation, CoreGraphics, ImageIO, ModelIO, QuartzCore, QuickLookThumbnailing, SceneKit, and SwiftUI
- Linked Swift runtime libraries include libswiftCore, libswiftDispatch, libswiftMetal, libswiftSceneKit, libswiftUI-related libraries, and others, several marked as weak
- The binary is a Quick Look preview extension (appex) bundled inside MakerLook.app

## Concepts
- macOS dynamic library linking
- otool
- Quick Look extension
- Swift runtime libraries

## Files
- `/Applications/MakerLook.app/Contents/PlugIns/MakerLookPreview.appex/Contents/MacOS/MakerLookPreview`

_Importance: 4 · Confidence: 1_
