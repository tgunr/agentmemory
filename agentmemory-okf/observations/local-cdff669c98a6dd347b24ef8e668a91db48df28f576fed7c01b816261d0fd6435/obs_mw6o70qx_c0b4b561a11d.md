---
type: FileRead
title: DXF Quick Look host app entry point
description: Swift/AppKit main.swift for the minimal DXF Quick Look container app
resource: agentmemory://observation/obs_mw6o70qx_c0b4b561a11d
tags: ["Swift AppKit", "Quick Look extensions", "Uniform Type Identifier", "macOS file preview", "DXF", "fileread"]
timestamp: 2026-11-07T17:21:20.263025+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 4
confidence: 1
---
# Summary

The read reveals the host application entry point for a DXF Quick Look project. It primarily launches a small informational AppKit window and relies on embedded Quick Look extensions to provide previews and thumbnails for .dxf files.

## Facts
- The app is a minimal AppKit container whose main jobs are declaring the com.autodesk.dxf UTI system-wide and embedding thumbnail and preview Quick Look extensions.
- It creates a 580x300 titled NSWindow with a non-editable NSTextView explaining that DXFThumbnail provides com.apple.quicklook.thumbnail and DXFPreview provides com.apple.quicklook.preview.
- The app terminates when the last window closes and does not need to remain running after installation.
- Included verification commands are qlmanage -m plugins | grep -i dxf, qlmanage -p Sample.dxf, and qlmanage -t -s 512 -o /tmp Sample.dxf, with qlmanage -r and qlmanage -r cache for resetting the Quick Look cache.

## Concepts
- Swift AppKit
- Quick Look extensions
- Uniform Type Identifier
- macOS file preview
- DXF

## Files
- `/Users/davec/Desktop/DXF/QuickLook/App/main.swift`

_Importance: 4 · Confidence: 1_
