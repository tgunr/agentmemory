---
type: CommandRun
title: Inspected macOS Quick Look extension Info.plists
description: Compared DXFThumbnail appex with working JSON Editor QLPreview appex
resource: agentmemory://observation/obs_mu9zwfcu_15fc1fdcb0c1
tags: ["macOS Quick Look", "Quick Look thumbnail extension", "NSExtension", "Info.plist", "appex", "QLThumbnailMinimumSize", "com.autodesk.dxf", "commandrun"]
timestamp: 2026-09-20T15:52:55.227751+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 5
confidence: 1
---
# Summary

A terminal command dumped the Quick Look extension manifests for DXFThumbnail and a known-working JSON Editor preview. The DXF thumbnail extension targets com.autodesk.dxf with a 16-point minimum thumbnail size and a DXF-specific principal class, while the JSON preview targets JSON types using the preview extension point. This comparison should help diagnose whether the DXF thumbnail extension configuration or execution is the problem.

## Facts
- Command read Info.plist for DXFThumbnail.appex in DXF Quick Look.app and for JSON Editor QLPreview.appex in JSON Editor.app; exit code was 0 with no error.
- Our DXF Thumbnail extension has bundle identifier com.davec.DXFQuickLook.Thumbnail, display name DXF Thumbnail, executable DXFThumbnail, package type XPC!, version 1.0 build 1, and LSMinimumSystemVersion 14.0.
- The DXF extension declares NSExtensionPointIdentifier com.apple.quicklook.thumbnail, principal class DXFThumbnail.DXFThumbnailProvider, and QLThumbnailMinimumSize 16.
- The DXF extension supports only content type com.autodesk.dxf in QLSupportedContentTypes.
- The DXF extension build metadata includes Xcode 2700/27A5194q, macOS SDK macosx27.0 build 26A5353p, platform macOS 27.0, and BuildMachineOSBuild 26A428.
- The working JSON Editor QLPreview extension has bundle identifier com.vladbadea.jsoneditor.qlpreview, display name JSON Editor QLPreview, version 2.11 build 65, and LSMinimumSystemVersion 12.0.
- The JSON Editor preview declares NSExtensionPointIdentifier com.apple.quicklook.preview, principal class JSONEditorQLPreview.QLPreviewViewController, QLIsDataBasedPreview false, and QLSupportsSearchableItems false.
- The JSON Editor preview supports public.json, public.jsonl, and public.json5; its build metadata includes Xcode 2650/17F42, macOS SDK macosx26.5 build 25F70, platform macOS 26.5, and BuildMachineOSBuild 25G72.
- The DXF plist output did not show QLIsDataBasedPreview or QLSupportsSearchableItems, while the working JSON Editor preview explicitly set QLIsDataBasedPreview to false.

## Concepts
- macOS Quick Look
- Quick Look thumbnail extension
- NSExtension
- Info.plist
- appex
- QLThumbnailMinimumSize
- com.autodesk.dxf

## Files
- `$HOME/Applications/DXF Quick Look.app/Contents/PlugIns/DXFThumbnail.appex/Contents/Info.plist`
- `/Applications/JSON Editor.app/Contents/PlugIns/JSON Editor QLPreview.appex/Contents/Info.plist`

_Importance: 5 · Confidence: 1_
