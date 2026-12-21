---
type: discovery
title: Inspected DXF Quick Look app extensions and code signing
description: Examined app bundle structure, Info.plist NSExtension entries, bundle IDs, and codesign status
resource: agentmemory://observation/obs_mu9znvqv_8182a2926c18
tags: ["macOS Quick Look extensions", "NSExtension Info.plist", "code signing adhoc", "CFBundleIdentifier", "discovery"]
timestamp: 2026-09-20T15:46:16.564909+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 5
confidence: 1
---
# Summary

Ran a terminal command to inspect the DXF Quick Look macOS app bundle, revealing its two Quick Look extensions (thumbnail and preview), their Info.plist extension attributes, bundle identifiers, and adhoc code-signing status. This matters for understanding how the app registers DXF file support with macOS Quick Look and whether extensions are properly signed.

## Facts
- App located at /Users/davec/Applications/DXF Quick Look.app
- Contains two app extensions: DXFThumbnail.appex and DXFPreview.appex under Contents/PlugIns
- DXFThumbnail: NSExtensionPointIdentifier=com.apple.quicklook.thumbnail, principal class=DXFThumbnail.DXFThumbnailProvider, bundle ID=com.davec.DXFQuickLook.Thumbnail, QLThumbnailMinimumSize=16, supported content type=com.autodesk.dxf
- DXFPreview: NSExtensionPointIdentifier=com.apple.quicklook.preview, principal class=DXFPreview.DXFPreviewProvider, bundle ID=com.davec.DXFQuickLook.Preview, supported content type=com.autodesk.dxf
- Both extensions are universal Mach-O bundles (x86_64 arm64), adhoc code signed, TeamIdentifier not set, sealed resources version 2

## Concepts
- macOS Quick Look extensions
- NSExtension Info.plist
- code signing adhoc
- CFBundleIdentifier

## Files
- `/Users/davec/Applications/DXF Quick Look.app/Contents/PlugIns/DXFThumbnail.appex/Contents/Info.plist`
- `/Users/davec/Applications/DXF Quick Look.app/Contents/PlugIns/DXFPreview.appex/Contents/Info.plist`

_Importance: 5 · Confidence: 1_
