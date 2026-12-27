---
type: CommandRun
title: Inspected QuickLook PreviewExtension configuration files
description: Ran cat/grep on bridging header, xcconfig, entitlements, and QLPreviewingController.h
resource: agentmemory://observation/obs_mw6pt9il_87d99546a6c7
tags: ["Quick Look extension", "Obj-C bridging header", "QLPreviewingController", "app sandbox entitlement", "commandrun"]
timestamp: 2026-11-07T18:06:37.673724+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 5
confidence: 1
---
# Summary

Inspected the QuickLook PreviewExtension project configuration to understand how the Swift target bridges Objective-C Quick Look APIs. The bridging header imports QuickLook and QuickLookUI frameworks, the xcconfig points to that header, entitlements enable app sandboxing, and the QLPreviewingController protocol exposes optional preview preparation methods used by the runtime via Obj-C selectors.

## Facts
- DXFPreview-Bridging-Header.h imports QuickLook/QuickLook.h and QuickLookUI/QuickLookUI.h to expose Obj-C Quick Look extension APIs to Swift
- DXFPreview.xcconfig sets SWIFT_OBJC_BRIDGING_HEADER = $(SRCROOT)/PreviewExtension/DXFPreview-Bridging-Header.h
- DXFPreview.entitlements enables com.apple.security.app-sandbox only
- QLPreviewingController protocol declares optional methods: preparePreviewOfSearchableItemWithIdentifier:queryString:completionHandler:, preparePreviewOfFileAtURL:completionHandler:, and providePreviewForFileRequest:completionHandler:
- Command ran in /Users/davec/Desktop/DXF/QuickLook/PreviewExtension with exit code 0

## Concepts
- Quick Look extension
- Obj-C bridging header
- QLPreviewingController
- app sandbox entitlement

## Files
- `/Users/davec/Desktop/DXF/QuickLook/PreviewExtension/DXFPreview-Bridging-Header.h`
- `/Users/davec/Desktop/DXF/QuickLook/PreviewExtension/DXFPreview.xcconfig`
- `/Users/davec/Desktop/DXF/QuickLook/PreviewExtension/DXFPreview.entitlements`
- `/Library/Developer/CommandLineTools/SDKs/MacOSX.sdk/System/Library/Frameworks/QuickLookUI.framework/Versions/A/Headers/QLPreviewingController.h`

_Importance: 5 · Confidence: 1_
