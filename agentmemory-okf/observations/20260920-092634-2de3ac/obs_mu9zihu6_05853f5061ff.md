---
type: CommandRun
title: Release Xcode build fails due to QuickLook provider inheritance
description: xcodebuild for DXFQuickLook reached the ThumbnailExtension Swift compilation and failed
resource: agentmemory://observation/obs_mu9zihu6_05853f5061ff
tags: ["xcodebuild", "Swift QuickLook thumbnailing", "multiple inheritance compile error", "Xcode Release build", "commandrun"]
timestamp: 2026-09-20T15:42:05.257856+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 6
confidence: 1
---
# Summary

A Release build of the DXFQuickLook scheme failed during Swift compilation in the QuickLook thumbnail extension. The immediate error is an invalid multiple inheritance declaration where the provider subclass inherits both NSObject and QLThumbnailProvider. This blocks the build and needs a corrected class declaration or protocol/conformance approach.

## Facts
- Command: xcodebuild -project DXFQuickLook.xcodeproj -scheme DXFQuickLook -configuration Release -derivedDataPath build build
- Build failed compiling DXFThumbnailProvider.swift at line 13:45 with [#MultipleInheritance]: multiple inheritance from NSObject and QLThumbnailProvider.
- The class is declared as final class DXFThumbnailProvider: NSObject, QLThumbnailProvider.
- The failing swift-frontend invocation targeted x86_64-apple-macos14.0 and included DXFPreviewRenderer.swift and DXFThumbnailProvider.swift.
- Output was truncated after the failed frontend command details.

## Concepts
- xcodebuild
- Swift QuickLook thumbnailing
- multiple inheritance compile error
- Xcode Release build

## Files
- `/Users/davec/Work/spotlights/DXF/ThumbnailExtension/DXFThumbnailProvider.swift`
- `/Users/davec/Work/spotlights/DXF/DXFQuickLook.xcodeproj`

_Importance: 6 · Confidence: 1_
