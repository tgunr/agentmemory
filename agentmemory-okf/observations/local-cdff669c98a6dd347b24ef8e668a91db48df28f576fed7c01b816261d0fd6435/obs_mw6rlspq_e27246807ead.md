---
type: FileRead
title: DXF QuickLook PreviewExtension Info.plist inspection
description: Examined Info.plist contents and xcodeproj references for the DXF QuickLook extension
resource: agentmemory://observation/obs_mw6rlspq_e27246807ead
tags: ["macOS QuickLook extension", "Info.plist configuration", "UTI (Uniform Type Identifier)", "Xcode project", "fileread"]
timestamp: 2026-11-07T18:56:48.539513+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 5
confidence: 1
---
# Summary

Inspected the PreviewExtension Info.plist to verify the QuickLook extension configuration, including supported DXF content types, bundle identifier, version strings, and XPC package type. Also confirmed the Xcode project references separate Info.plist files for the main app, preview extension, and thumbnail extension targets.

## Facts
- Info.plist path: /Users/davec/Desktop/DXF/QuickLook/PreviewExtension/Info.plist, 1426 bytes, modified Sep 27 08:53
- CFBundleShortVersionString = 1.0, CFBundleVersion = 1, CFBundlePackageType = XPC!
- CFBundleIdentifier = $(PRODUCT_BUNDLE_IDENTIFIER), CFBundleExecutable = $(EXECUTABLE_NAME)
- NSExtensionPointIdentifier = com.apple.quicklook.preview, principal class = $(PRODUCT_MODULE_NAME).DXFPreviewProvider
- QLIsDataBasedPreview = false, QLSupportsSearchableItems = false
- Supported UTIs: com.autodesk.mac.dxf, com.autodesk.dxf, com.atomicgeese.dxf, com.canva.affinity.dxf
- Xcode project references three Info.plist files: App/Info.plist, PreviewExtension/Info.plist, ThumbnailExtension/Info.plist

## Concepts
- macOS QuickLook extension
- Info.plist configuration
- UTI (Uniform Type Identifier)
- Xcode project

## Files
- `/Users/davec/Desktop/DXF/QuickLook/PreviewExtension/Info.plist`
- `/Users/davec/Desktop/DXF/QuickLook/DXFQuickLook.xcodeproj/project.pbxproj`

_Importance: 5 · Confidence: 1_
