---
type: CommandRun
title: Release build of DXF QuickLook extensions after XcodeGen generation
description: Generated the XcodeGen project and ran a code-signing-disabled Release build in ~/Desktop/DXF/QuickLook.
resource: agentmemory://observation/obs_mw9pj1f4_4e923e6b2be7
tags: ["XcodeGen", "xcodebuild Release build", "macOS Quick Look extensions", "libredwg", "arm64 macOS", "commandrun"]
timestamp: 2026-11-09T20:21:59.148291+00:00
source: agentmemory
session_id: local-e9faad17b851415562080c7ac786bbf23870d766696441da958c3ce6b4883667
importance: 5
confidence: 1
---
# Summary

The command regenerated the XcodeGen project and attempted a Release build of the DXF QuickLook thumbnail and preview extensions. The log shows clang link steps against Homebrew libredwg, but the truncation prevents confirming the final build result.

## Facts
- Ran xcodegen generate in ~/Desktop/DXF/QuickLook and created /Users/davec/Desktop/DXF/QuickLook/DXFQuickLook.xcodeproj.
- Ran xcodebuild with project DXFQuickLook.xcodeproj, scheme DXFQuickLook, configuration Release, derivedDataPath build, and CODE_SIGNING_ALLOWED=NO.
- Build output shows arm64-apple-macos14.0 targets using Xcode SDK MacOSX27.2.sdk and linking DXFThumbnail.appex and DXFPreview.appex NSExtension executables.
- Both extensions link /opt/homebrew/opt/libredwg/lib/libredwg.a and -lz, with extension entry point _NSExtensionMain.
- Captured output was truncated and did not show a final BUILD SUCCEEDED or BUILD FAILED status.

## Concepts
- XcodeGen
- xcodebuild Release build
- macOS Quick Look extensions
- libredwg
- arm64 macOS

## Files
- `/Users/davec/Desktop/DXF/QuickLook/DXFQuickLook.xcodeproj`
- `/opt/homebrew/opt/libredwg/lib/libredwg.a`

_Importance: 5 · Confidence: 1_
