---
type: CommandRun
title: Inspect Quick Look thumbnail extension Info.plist files
description: Compared NSExtension configs for Diagrams, CleanShot X, and FreeCAD qlgenerator
resource: agentmemory://observation/obs_mua087d8_7b594a316ece
tags: ["Quick Look thumbnail extension", "NSExtension Info.plist", "macOS QuickLook qlgenerator", "commandrun"]
timestamp: 2026-09-20T16:02:04.744764+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 3
confidence: 1
---
# Summary

Ran a terminal command to inspect Quick Look thumbnail extension metadata for Diagrams, CleanShot X, and FreeCAD. Both Setapp apps expose standard Quick Look thumbnail extensions with distinct content type identifiers and principal classes. FreeCAD's qlgenerator has no NSExtension section, suggesting it uses a legacy QuickLook generator rather than the modern app extension model.

## Facts
- Diagrams Setapp thumbnail appex: QLSupportedContentTypes = app.diagrams.Diagrams.diagram, NSExtensionPointIdentifier = com.apple.quicklook.thumbnail, NSExtensionPrincipalClass = QuickLookThumbnailExtension.QuickLookThumbnailProvider
- CleanShot X thumbnail appex: QLSupportedContentTypes = com.cleanshot.document, extension point = com.apple.quicklook.thumbnail, principal class = QuickLookThumbnailingExtension.ThumbnailProvider, copyright = Copyright © MTW. All rights reserved.
- FreeCAD QuicklookFCStd.qlgenerator: no NSExtension matches found (grep exit code 1)
- Command used plutil -p with grep -A to extract NSExtension sections from three Info.plist files

## Concepts
- Quick Look thumbnail extension
- NSExtension Info.plist
- macOS QuickLook qlgenerator

## Files
- `/Applications/Setapp/Diagrams.app/Contents/PlugIns/QuickLookThumbnailExtension.appex/Contents/Info.plist`
- `/Applications/Setapp/CleanShot X.app/Contents/PlugIns/QuickLookThumbnailingExtension.appex/Contents/Info.plist`
- `/Applications/FreeCAD.app/Contents/Library/QuickLook/QuicklookFCStd.qlgenerator/Contents/Info.plist`

_Importance: 3 · Confidence: 1_
