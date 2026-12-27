---
type: discovery
title: Inspected DXF Quick Look app extension Info.plist files
description: Ran PlistBuddy on DXFPreview.appex and DXFThumbnail.appex Info.plist files
resource: agentmemory://observation/obs_mw6mlupj_affb16fc080b
tags: ["macOS Quick Look app extension", "Info.plist", "NSExtensionPointIdentifier", "UTI", "拡張機能", "discovery"]
timestamp: 2026-11-07T16:36:53.044992+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 3
confidence: 1
---
# Summary

Read the Info.plist files for the two Quick Look app extensions bundled in DXF Quick Look.app to document their bundle identifiers, extension points, principal classes, and supported UTIs. This captures how the app integrates with macOS Quick Look for previewing and thumbnailing DXF files.

## Facts
- CFBundleIdentifier for preview extension: com.davec.DXFQuickLook2.Preview
- CFBundleIdentifier for thumbnail extension: com.davec.DXFQuickLook2.Thumbnail
- Preview NSExtensionPointIdentifier: com.apple.quicklook.preview; principal class DXFPreview.DXFPreviewProvider
- Thumbnail NSExtensionPointIdentifier: com.apple.quicklook.thumbnail; principal class DXFThumbnail.DXFThumbnailProvider
- Both extensions support DXF UTIs: com.autodesk.mac.dxf, com.autodesk.dxf, com.atomicgeese.dxf, com.canva.affinity.dxf
- Both are XPC package type, version 1.0, built with Xcode 27.0 / macOS SDK 27.0, minimum system version 14.0

## Concepts
- macOS Quick Look app extension
- Info.plist
- NSExtensionPointIdentifier
- UTI
- 拡張機能

## Files
- `/Users/davec/Applications/DXF Quick Look.app/Contents/PlugIns/DXFPreview.appex/Contents/Info.plist`
- `/Users/davec/Applications/DXF Quick Look.app/Contents/PlugIns/DXFThumbnail.appex/Contents/Info.plist`

_Importance: 3 · Confidence: 1_
