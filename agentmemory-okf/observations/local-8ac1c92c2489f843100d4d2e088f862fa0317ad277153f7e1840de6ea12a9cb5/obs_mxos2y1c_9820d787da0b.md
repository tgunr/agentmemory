---
type: CommandRun
title: Inspect macOS App Bundle and Dependencies
description: Analyzing WarpOss.app structure and dynamic libraries
resource: agentmemory://observation/obs_mxos2y1c_9820d787da0b
tags: ["macOS app bundle", "dynamic library dependencies", "otool", "macOS frameworks", "commandrun"]
timestamp: 2026-12-15T14:09:42.096833+00:00
source: agentmemory
session_id: local-8ac1c92c2489f843100d4d2e088f862fa0317ad277153f7e1840de6ea12a9cb5
importance: 4
confidence: 1
---
# Summary

The user inspected the macOS application bundle for WarpOss to verify its internal structure and dynamic library dependencies. The inspection reveals that the app relies heavily on system-level macOS frameworks but contains no bundled third-party frameworks.

## Facts
- The App bundle directory structure includes Contents/MacOS, Contents/Resources, and Contents/Info.plist
- The 'Frameworks' directory within the bundle is currently empty
- Main binary 'warp-oss' depends on several system frameworks: MetalKit, UserNotifications, Security, CoreFoundation, AudioToolbox, CoreAudio, AppKit, QuartzCore, and Foundation
- No custom third-party frameworks are present in the bundle's internal Frameworks folder

## Concepts
- macOS app bundle
- dynamic library dependencies
- otool
- macOS frameworks

## Files
- `target/debug/bundle/osx/WarpOss.app/Contents/MacOS/warp-oss`
- `target/debug/bundle/osx/WarpOss.app/Contents/Info.plist`

_Importance: 4 · Confidence: 1_
