---
type: file_edit
title: Updated DXF Quick Look extension QLSupportedContentTypes
description: Added com.autodesk.dxf alias alongside com.autodesk.mac.dxf to both thumbnail and preview extensions
resource: agentmemory://observation/obs_mua043lf_010e74c3a7d4
tags: ["Quick Look extension", "QLSupportedContentTypes", "UTI", "macOS code signing", "Info.plist", "file_edit"]
timestamp: 2026-09-20T15:58:53.232739+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 5
confidence: 1
---
# Summary

Modified the installed DXF Quick Look app's thumbnail and preview extension Info.plist files so both Quick Look extensions declare support for com.autodesk.mac.dxf and com.autodesk.dxf UTIs. Re-signed all bundles with an ad-hoc signature after plist edits so macOS accepts the changes.

## Facts
- App: $HOME/Applications/DXF Quick Look.app
- Thumbnail extension plist: Contents/PlugIns/DXFThumbnail.appex/Contents/Info.plist
- Preview extension plist: Contents/PlugIns/DXFPreview.appex/Contents/Info.plist
- Both extensions QLSupportedContentTypes now contain com.autodesk.mac.dxf and com.autodesk.dxf
- Re-signed DXFThumbnail.appex, DXFPreview.appex, and main app with ad-hoc signature (codesign -f -s -)
- Command exited 0 with no errors

## Concepts
- Quick Look extension
- QLSupportedContentTypes
- UTI
- macOS code signing
- Info.plist

## Files
- `$HOME/Applications/DXF Quick Look.app/Contents/PlugIns/DXFThumbnail.appex/Contents/Info.plist`
- `$HOME/Applications/DXF Quick Look.app/Contents/PlugIns/DXFPreview.appex/Contents/Info.plist`

_Importance: 5 · Confidence: 1_
