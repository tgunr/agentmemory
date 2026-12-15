---
type: CommandRun
title: Search for DXF QuickLook projects
description: Locating DXF preview and QuickLook related source files
resource: agentmemory://observation/obs_mw6ncotj_d8c47ee34447
tags: ["QuickLook plugin", "DXF file format", "iOS/macOS entitlements", "Swift bridging header", "commandrun"]
timestamp: 2026-11-07T16:57:45.125699+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 4
confidence: 1
---
# Summary

The user attempted to locate all DXF-related QuickLook projects and identify the principal provider class. While file paths were successfully discovered via find, the deep grep search timed out before returning results.

## Facts
- Found project at /Users/davec/Desktop/DXF/dxf-quicklook
- Principal class DXFPreviewProvider located in /Users/davec/Desktop/DXF/QuickLook/PreviewExtension/DXFPreviewProvider.swift
- Files include entitlements, xcconfig, and bridging headers for DXF QuickLook
- The grep command for the principal class timed out after 180s

## Concepts
- QuickLook plugin
- DXF file format
- iOS/macOS entitlements
- Swift bridging header

## Files
- `/Users/davec/Desktop/DXF/dxf-quicklook`
- `/Users/davec/Desktop/DXF/QuickLook/Shared/DXFPreviewRenderer.swift`
- `/Users/davec/Desktop/DXF/QuickLook/PreviewExtension/DXFPreviewProvider.swift`

_Importance: 4 · Confidence: 1_
