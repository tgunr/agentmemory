---
type: CommandRun
title: Inspected DXF Quick Look plugin binary dependencies and QuickLook SDK
description: otool -L on DXFPreview app extension and SDK header search for QLPreviewProvider
resource: agentmemory://observation/obs_mw6pow7r_46027c426c6d
tags: ["macOS Quick Look plug-in", "otool -L dynamic library dependencies", "QuickLook framework SDK headers", "QLPreviewProvider", "commandrun"]
timestamp: 2026-11-07T18:03:13.812315+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 5
confidence: 1
---
# Summary

Ran otool -L to list dynamic library dependencies of the DXFPreview Quick Look app extension, then probed the macOS SDK QuickLook framework for QLPreviewProvider-related symbols. The binary links against QuickLookUI and several Swift libraries, confirming it is a Swift-based Quick Look plug-in, but the header grep did not surface QLPreviewProvider class definitions in the checked location.

## Facts
- Binary: /Users/davec/Applications/DXF Quick Look.app/Contents/PlugIns/DXFPreview.appex/Contents/MacOS/DXFPreview (architecture x86_64)
- Linked system frameworks: Foundation, AppKit, CoreGraphics, CoreText, QuickLookUI
- Linked Swift libraries include libswiftCore, libswiftCoreFoundation, libswiftCoreImage, libswiftQuickLookUI, and others (many marked weak)
- SDK contains QuickLook.swiftcrossimport and module.modulemap under QuickLook.framework/Modules
- No direct class/protocol matches for QLPreviewProvider, QLPreviewingController, or QLPreviewReply were printed from the QuickLook headers

## Concepts
- macOS Quick Look plug-in
- otool -L dynamic library dependencies
- QuickLook framework SDK headers
- QLPreviewProvider

## Files
- `/Users/davec/Applications/DXF Quick Look.app/Contents/PlugIns/DXFPreview.appex/Contents/MacOS/DXFPreview`
- `/System/Library/Frameworks/QuickLook.framework/Headers/QuickLook.h`

_Importance: 5 · Confidence: 1_
