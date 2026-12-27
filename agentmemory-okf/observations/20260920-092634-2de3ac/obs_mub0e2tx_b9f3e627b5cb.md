---
type: CommandRun
title: xcodebuild Release build fails on code signing (errSecInternalComponent)
description: Building DXFQuickLook scheme, Release config, derivedDataPath build, on macOS x86_64 (My Mac)
resource: agentmemory://observation/obs_mub0e2tx_b9f3e627b5cb
tags: ["xcodebuild", "code signing", "errSecInternalComponent", "Developer ID Application", "app extension (appex) signing", "Xcode project build configuration", "commandrun"]
timestamp: 2026-09-21T08:54:24.976560+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 7
confidence: 1
---
# Summary

A Release build of the DXFQuickLook Xcode project was invoked with a custom derived data path. The build succeeded through compilation and dependency-graph setup but aborted at the code-signing step for the DXFPreview.appex extension with errSecInternalComponent, a signing/security-framework error. The extension signing failure blocks a usable Release build and likely requires investigating the Developer ID certificate, entitlements, or provisioning setup.

## Facts
- Build command: xcodebuild -project DXFQuickLook.xcodeproj -scheme DXFQuickLook -configuration Release -derivedDataPath build build, output truncated after last 50 lines.
- Target dependency graph: DXFQuickLook depends on DXFPreview and DXFThumbnail; both have no dependencies.
- Code signing of DXFPreview.appex (Release, target DXFPreview) failed with errSecInternalComponent; signing identity "Developer ID Application: David Carlton (BG856GB4D8)", certificate hash 719BE53BF56BDE02ED04931890D75CF74E9E9E12.
- Command used codesign --force --sign 719BE53BF56BDE02ED04931890D75CF74E9E9E12 -o runtime --entitlements .../DXFPreview.appex.xcent --requirements= designated=> anchor apple generic and identifier "$self.identifier" ... --timestamp=none --generate-entitlement-der, which failed with nonzero exit.
- Build directory: /Users/davec/Work/spotlights/DXF/build/Build/Products/Release containing DXFPreview.appex and DXFThumbnail.appex.dSYM generation proceeding afterward.

## Concepts
- xcodebuild
- code signing
- errSecInternalComponent
- Developer ID Application
- app extension (appex) signing
- Xcode project build configuration

## Files
- `/Users/davec/Work/spotlights/DXF/DXFQuickLook.xcodeproj`
- `/Users/davec/Work/spotlights/DXF/build/Build/Products/Release/DXFPreview.appex`
- `/Users/davec/Work/spotlights/DXF/build/Build/Products/Release/DXFThumbnail.appex`

_Importance: 7 · Confidence: 1_
