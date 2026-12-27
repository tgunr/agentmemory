---
type: CommandRun
title: Inspect macOS Quick Look extensions claiming DXF
description: Checked iPreview, MakerLook, and a newly installed DXF Quick Look preview extension
resource: agentmemory://observation/obs_mw6yur5m_d3dbf8cf150c
tags: ["macOS Quick Look", "Quick Look app extension", "NSExtensionPointIdentifier com.apple.quicklook.preview", "Uniform Type Identifier com.autodesk.mac.dxf", "pluginkit", "PlistBuddy", "commandrun"]
timestamp: 2026-11-07T22:19:43.734868+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 6
confidence: 1
---
# Summary

A terminal command inspected macOS Quick Look preview extensions and which ones claim DXF content. Both iPreview and MakerLook advertise the Autodesk DXF UTI, but MakerLook is disabled; a new DXF Quick Look extension is enabled, making this useful for diagnosing why DXF previews behave unexpectedly.

## Facts
- iPreview extension at /Applications/iPreview.app/Contents/PlugIns/Preview.appex/Contents/Info.plist has NSExtensionPointIdentifier com.apple.quicklook.preview and lists com.autodesk.mac.dxf among claimed DXF identifiers.
- MakerLook extension at /Applications/MakerLook.app/Contents/PlugIns/MakerLookPreview.appex/Contents/Info.plist claims com.atomicgeese.dxf, com.autodesk.mac.dxf, and com.canva.affinity.dxf, and is disabled in pluginkit.
- pluginkit shows com.findergg.iPreview.Preview(3.3.0) enabled and com.atomicgeese.makerlook.Preview(1.1.4) disabled; com.davec.DXFQuickLook2.Preview(1.0) is enabled at /Users/davec/Applications/DXF Quick Look.app/Contents/PlugIns/DXFPreview.appex, installed/updated 2026-11-07 22:18:51 UTC.
- iPreview's QLSupportedContentTypes array includes public.data, public.json, public.css, Swift/C/C++/Objective-C source types, com.apple.disk-image-dart, org.dartlang.dart, script types, YAML, JavaScript, Java, BBEdit SCSS, Kotlin, and dynamic UTI patterns.
- Other enabled Quick Look preview extensions include Safari Quick Look Preview, Icon Composer Quick Look Preview, OFD_Preview, Spark Preview, PinwheelPreviewer, JSON Editor QLPreview, CalendarUI SpotlightEventPreview, and Gapplin SVGPreview.

## Concepts
- macOS Quick Look
- Quick Look app extension
- NSExtensionPointIdentifier com.apple.quicklook.preview
- Uniform Type Identifier com.autodesk.mac.dxf
- pluginkit
- PlistBuddy

## Files
- `/Applications/iPreview.app/Contents/PlugIns/Preview.appex/Contents/Info.plist`
- `/Applications/MakerLook.app/Contents/PlugIns/MakerLookPreview.appex/Contents/Info.plist`
- `/Users/davec/Applications/DXF Quick Look.app/Contents/PlugIns/DXFPreview.appex`

_Importance: 6 · Confidence: 1_
