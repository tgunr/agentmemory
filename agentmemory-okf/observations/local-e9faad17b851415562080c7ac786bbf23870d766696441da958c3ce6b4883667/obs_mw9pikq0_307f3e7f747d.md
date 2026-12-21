---
type: FileRead
title: Xcode project.yml for DXFQuickLook macOS app
description: XcodeGen configuration for a Quick Look host app and DXFThumbnail/DXFPreview extensions
resource: agentmemory://observation/obs_mw9pikq0_307f3e7f747d
tags: ["XcodeGen project.yml", "macOS Quick Look", "app extension embedding", "UTI registration", "LibreDWG static library", "Swift-Objective-C bridging header", "Developer ID code signing", "arm64-only build", "fileread"]
timestamp: 2026-11-09T20:21:37.509000+00:00
source: agentmemory
session_id: local-e9faad17b851415562080c7ac786bbf23870d766696441da958c3ce6b4883667
importance: 6
confidence: 1
---
# Summary

The read exposed an XcodeGen project.yml for a macOS CAD Quick Look app with DXFThumbnail and DXFPreview extensions. It configures manual Developer ID signing, hardened runtime, LibreDWG static linking, an arm64-only build, UTI and document-type registration for DWG/DXF files, and embedding both extensions into the host app. The output was truncated in the DXFThumbnail target, so some extension settings are unavailable.

## Facts
- The file defines an XcodeGen project named DXFQuickLook with bundleIdPrefix com.davec, macOS deployment target 14.0, createIntermediateGroups true, and groupSortPosition top.
- Base build settings use SWIFT_VERSION 5.0, MARKETING_VERSION 0.1.0, CURRENT_PROJECT_VERSION 1, Manual code signing with Developer ID Application, DEVELOPMENT_TEAM BG856GB4D8, code signing required and allowed, ENABLE_HARDENED_RUNTIME YES, SWIFT_STRICT_CONCURRENCY minimal, and DEAD_CODE_STRIPPING YES.
- The project links LibreDWG via LIBREDWG_DIR /opt/homebrew/opt/libredwg, header search path $(LIBREDWG_DIR)/include, and Swift bridging header $(SRCROOT)/Shared/Shared-Bridging-Header.h.
- ARCHS is arm64 and ONLY_ACTIVE_ARCH is YES because LibreDWG ships an arm64-only static library and the app targets Apple Silicon only.
- Debug uses SWIFT_OPTIMIZATION_LEVEL -Onone with DEBUG compilation condition; Release uses -O.
- The host target DXFQuickLook is a macOS application with sources App, bundle identifier com.davec.DXFQuickLook2, product name CAD Quick Look, entitlements App/DXFQuickLook.entitlements, and Info.plist at App/Info.plist.
- App/Info.plist sets CFBundleName and CFBundleDisplayName to CAD Quick Look, LSMinimumSystemVersion 14.0, public.app-category.graphics-design, NSPrincipalClass NSApplication, and UTI declarations for com.autodesk.dwg and com.autodesk.dxf with file extensions dwg and dxf and MIME types image/vnd.dwg, application/acad, application/x-acad, image/vnd.dxf, and application/dxf.
- The host app registers document types for AutoCAD Drawing and AutoCAD DXF Drawing with role Viewer and LSHandlerRank Alternate for com.autodesk.dwg and com.autodesk.dxf.
- The host app embeds dependencies DXFThumbnail and DXFPreview with embed true; its scheme has an empty testTargets list.
- The DXFThumbnail target begins as a macOS app-extension with sources ThumbnailExtension and Shared, but the read output is truncated after PRODUCT_ so its remaining settings are not visible.

## Concepts
- XcodeGen project.yml
- macOS Quick Look
- app extension embedding
- UTI registration
- LibreDWG static library
- Swift-Objective-C bridging header
- Developer ID code signing
- arm64-only build

## Files
- `/Users/davec/Desktop/DXF/QuickLook/project.yml`

_Importance: 6 · Confidence: 1_
