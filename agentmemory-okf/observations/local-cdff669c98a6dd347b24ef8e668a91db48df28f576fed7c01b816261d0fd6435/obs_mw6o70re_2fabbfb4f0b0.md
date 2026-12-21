---
type: FileRead
title: Read DXF Quick Look preview provider implementation
description: Inspecting DXFPreviewProvider.swift for the Quick Look preview entry point and placeholder behavior
resource: agentmemory://observation/obs_mw6o70re_2fabbfb4f0b0
tags: ["Swift", "Quick Look preview extension", "QLPreviewProvider", "AppKit", "Swift concurrency nonisolated", "XcodeGen", "macOS framework resolution", "DXF preview placeholder", "fileread"]
timestamp: 2026-11-07T17:21:20.279569+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 6
confidence: 1
---
# Summary

The file implements the Quick Look preview entry point for DXF files using a locally declared Obj-C protocol surface instead of QuickLookUI. Current rendering is only a placeholder, and search previews are unimplemented with an error. This matters because parsed scene rendering remains pending under Task 4 while the extension must work around a framework module resolution issue.

## Facts
- The file is /Users/davec/Desktop/DXF/QuickLook/PreviewExtension/DXFPreviewProvider.swift, 51 lines and 2478 bytes.
- It defines final class DXFPreviewProvider: NSObject, LocalQLPreviewProvider with nonisolated providePreviewForFileRequest and preparePreviewOfSearchableItem methods.
- The file imports AppKit, Foundation, and QuickLook but avoids importing QuickLookUI because XcodeGen-built app extensions on macOS 27 are not resolving that framework as a Swift module.
- providePreviewForFileRequest derives a name from request.fileURL.deletingPathExtension().lastPathComponent and creates a 1024 by 1024 CGSize for a QLPreviewReply with contextSize and isBitmap: true.
- The preview closure calls DXFPreviewRenderer.drawPlaceholder(in: ctx, size: size, title: name, subtitle: "DXF preview"), and reply.title is set to request.fileURL.lastPathComponent.
- A TODO(Task 4) note says the parsed scene should replace the placeholder.
- preparePreviewOfSearchableItem returns a nil reply and an NSError in domain com.davec.DXFQuickLook with code 1 and localized description "Search preview not implemented yet."

## Concepts
- Swift
- Quick Look preview extension
- QLPreviewProvider
- AppKit
- Swift concurrency nonisolated
- XcodeGen
- macOS framework resolution
- DXF preview placeholder

## Files
- `/Users/davec/Desktop/DXF/QuickLook/PreviewExtension/DXFPreviewProvider.swift`

_Importance: 6 · Confidence: 1_
