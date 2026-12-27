---
type: CommandRun
title: Inspected macOS Quick Look app code signing and extension structure
description: Compared DXF Quick Look app against working Suspicious Package and Diagrams reference extensions
resource: agentmemory://observation/obs_mua0ijgw_f0f23a00832f
tags: ["macOS Quick Look extensions", "code signing", "appex", "NSExtension Info.plist", "commandrun"]
timestamp: 2026-09-20T16:10:06.990456+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 5
confidence: 1
---
# Summary

Ran codesign and plutil commands to inspect the DXF Quick Look app and its appex extension, then compared against working reference Quick Look extensions from Suspicious Package and Diagrams. The investigation confirmed the DXF app and extension are both ad-hoc signed with no team identifier, and captured the expected NSExtension dictionary structure from a working Quick Look preview extension for reference.

## Facts
- DXF Quick Look app at /Users/davec/Applications/DXF Quick Look.app is code-signed ad-hoc with identifier com.davec.DXFQuickLook
- DXFPreview.appex extension at Contents/PlugIns/DXFPreview.appex is signed ad-hoc with identifier com.davec.DXFQuickLook.Preview
- Both app and extension use TeamIdentifier=not set and have sealed resources with 0 internal requirements
- Suspicious Package.app contains SuspiciousPackagePreviewExtension.appex but not SuspiciousPackageAppExtension.appex
- Diagrams.app QuickLookPreviewExtension.appex Info.plist declares NSExtensionPointIdentifier com.apple.quicklook.preview
- Diagrams preview supports UTI app.diagrams.Diagrams.diagram with principal class QuickLookPreviewExtension.QuickLookPreviewController

## Concepts
- macOS Quick Look extensions
- code signing
- appex
- NSExtension Info.plist

## Files
- `/Users/davec/Applications/DXF Quick Look.app`
- `/Users/davec/Applications/DXF Quick Look.app/Contents/PlugIns/DXFPreview.appex`
- `/Applications/Suspicious Package.app/Contents/PlugIns/SuspiciousPackagePreviewExtension.appex`
- `/Applications/Setapp/Diagrams.app/Contents/PlugIns/QuickLookPreviewExtension.appex/Contents/Info.plist`

_Importance: 5 · Confidence: 1_
