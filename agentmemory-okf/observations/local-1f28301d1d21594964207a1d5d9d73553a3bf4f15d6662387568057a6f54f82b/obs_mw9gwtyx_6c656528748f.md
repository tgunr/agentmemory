---
type: CommandRun
title: Add DWG support to DXF Quick Look plugin
description: Modified Swift providers and project.yml to integrate libredwg and declare DWG UTIs
resource: agentmemory://observation/obs_mw9gwtyx_6c656528748f
tags: ["LibreDWG integration", "Quick Look extension", "UTI declaration", "static library linking", "DWG support", "commandrun"]
timestamp: 2026-11-09T16:20:46.111629+00:00
source: agentmemory
session_id: local-1f28301d1d21594964207a1d5d9d73553a3bf4f15d6662387568057a6f54f82b
importance: 7
confidence: 1
---
# Summary

A Python patch script extended the DXF Quick Look project to support DWG files alongside DXF. It switched both preview and thumbnail providers from DXFFile.load to CADFile.shapes, wired the libredwg static library into both app extension targets, registered DWG UTIs and document types in the host app, and added DWG/dyn.* to the supported content types of both extensions.

## Facts
- Ran python3 script in /Users/davec/Desktop/DXF/QuickLook to patch source and project.yml
- Replaced DXFFile.load(url:) with CADFile.shapes(for:) in DXFPreviewProvider.swift and DXFThumbnailProvider.swift
- Added LIBREDWG_DIR, HEADER_SEARCH_PATHS, SWIFT_OBJC_BRIDGING_HEADER to project.yml base settings
- Added OTHER_LDFLAGS linking /opt/homebrew/opt/libredwg/lib/libredwg.a -lz to both Thumbnail and Preview targets
- Added com.autodesk.dwg and dyn.ah62d4rv4ge80k75h to QLSupportedContentTypes in both extensions
- Added UTImportedTypeDeclarations for com.autodesk.dwg (AutoCAD Drawing) and CFBundleDocumentTypes entries in host app Info.plist section
- Command exit code 0, no errors

## Concepts
- LibreDWG integration
- Quick Look extension
- UTI declaration
- static library linking
- DWG support

## Files
- `/Users/davec/Desktop/DXF/QuickLook/PreviewExtension/DXFPreviewProvider.swift`
- `/Users/davec/Desktop/DXF/QuickLook/ThumbnailExtension/DXFThumbnailProvider.swift`
- `/Users/davec/Desktop/DXF/QuickLook/project.yml`

_Importance: 7 · Confidence: 1_
