---
type: discovery
title: Inspected Quick Look extensions for Diagrams and Judo apps
description: Terminal command read Info.plist and codesign metadata for two Quick Look app extensions
resource: agentmemory://observation/obs_mua0hx21_6d65a57ead00
tags: ["Quick Look Extension", "Info.plist", "codesign", "macOS app extension", "discovery"]
timestamp: 2026-09-20T16:09:37.943191+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 4
confidence: 1
---
# Summary

Ran plutil and codesign commands to inspect the Quick Look thumbnail/preview extensions bundled inside the Diagrams and Judo macOS applications. The output captured full Info.plist dictionaries and code signing identities, revealing bundle identifiers, version numbers, team identifiers, supported UTIs, principal classes, and minimum system versions for each extension.

## Facts
- Diagrams QuickLookThumbnailExtension: CFBundleIdentifier app.diagrams.DiagramsMac-setapp.QuickLookThumbnailExtension, version 2.3.9 (build 20309005), TeamIdentifier 794PTYRX57, signed Sep 13 2025, supports content type app.diagrams.Diagrams.diagram, principal class QuickLookThumbnailExtension.QuickLookThumbnailProvider, QLThumbnailMinimumDimension 0, LSMinimumSystemVersion 12.0
- Judo QuickLookPreviewExtension: CFBundleIdentifier app.judo.Judo.QuickLookPreviewExtension, version 7.0.7 (build 2596), TeamIdentifier WDEZX8QD47, Runtime Version 15.5.0, supports content type app.judo.judo with QLSupportsSearchableItems true and QLIsDataBasedPreview false, principal class QuickLookPreviewExtension.PreviewViewController, LSMinimumSystemVersion 13.0
- Both extensions are XPC! package type, Mach-O universal arm64 bundles with embedded CodeDirectory and sealed resources
- Diagrams built with Xcode 2600 (DTXcodeBuild 17A321, macosx26.0); Judo built with Xcode 1640 (DTXcodeBuild 16F6, macosx15.5)

## Concepts
- Quick Look Extension
- Info.plist
- codesign
- macOS app extension

## Files
- `/Applications/Setapp/Diagrams.app/Contents/PlugIns/QuickLookThumbnailExtension.appex/Contents/Info.plist`
- `/Applications/Judo.app/Contents/PlugIns/QuickLookPreviewExtension.appex/Contents/Info.plist`

_Importance: 4 · Confidence: 1_
