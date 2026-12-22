---
type: CommandRun
title: DXF Quick Look build fails on missing QLPreviewReply type
description: Install script ran and plist verified, but Swift compilation failed
resource: agentmemory://observation/obs_mua0am1d_eb907625d429
tags: ["Swift compilation error", "Quick Look extension", "QLPreviewReply", "Info.plist configuration", "commandrun"]
timestamp: 2026-09-20T16:03:57.071193+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 5
confidence: 1
---
# Summary

The installation script attempted to build and install a Quick Look extension for DXF files, but compilation failed because QLPreviewReply is not in scope in DXFPreviewProvider.swift. Despite the build failure, the Info.plist is correctly configured with the Quick Look extension point identifier, DXF content type support, and the DXFPreviewProvider principal class.

## Facts
- Command: DEST="$HOME/Applications" bash scripts/install.sh followed by plutil check on Info.plist
- Build failed: cannot find type 'QLPreviewReply' in DXFPreviewProvider.swift at lines 18, 27, and 43
- Source file: /Users/davec/Work/spotlights/DXF/PreviewExtension/DXFPreviewProvider.swift
- plist NSExtension point: com.apple.quicklook.preview
- plist QLSupportedContentTypes: com.autodesk.dxf
- plist principal class: DXFPreview.DXFPreviewProvider

## Concepts
- Swift compilation error
- Quick Look extension
- QLPreviewReply
- Info.plist configuration

## Files
- `scripts/install.sh`
- `/Users/davec/Work/spotlights/DXF/PreviewExtension/DXFPreviewProvider.swift`
- `$HOME/Applications/DXF Quick Look.app/Contents/PlugIns/DXFPreview.appex/Contents/Info.plist`

_Importance: 5 · Confidence: 1_
