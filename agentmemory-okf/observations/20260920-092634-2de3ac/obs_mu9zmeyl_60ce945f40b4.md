---
type: CommandRun
title: Built and installed DXF Quick Look app with extensions
description: Release build succeeded and installed to ~/Applications, Quick Look cache reset
resource: agentmemory://observation/obs_mu9zmeyl_60ce945f40b4
tags: ["macOS Quick Look extension", ".appex plugin", "Xcode build xcodebuild", "xcodegen project.yml", "pluginkit verification", "qlmanage thumbnail/preview", "install script", "commandrun"]
timestamp: 2026-09-20T15:45:08.154685+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 5
confidence: 1
---
# Summary

The DXF Quick Look bundle and its preview/thumbnail extensions were built in Release configuration via scripts/install.sh, which regenerated the Xcode project from project.yml. The app was installed to the user's Applications folder and the Quick Look cache was reset, providing a working local install for manual verification of DXF previews and thumbnails.

## Facts
- Build products found: build/Build/Products/Release/DXF Quick Look.app, build/Build/Products/Release/DXFPreview.appex, build/Build/Products/Release/DXFThumbnail.appex
- scripts/install.sh regenerates the Xcode project from project.yml and performs a Release build
- xcodebuild emitted a warning about multiple matching destinations; it chose platform:macOS, arch:arm64, name:My Mac
- Build Succeeded (xcbeautify 3.2.1); exit code 0
- Installed to /Users/davec/Applications/DXF Quick Look.app, then reset the Quick Look cache
- Install script also printed verification commands: pluginkit -m -v -p com.apple.quicklook.preview|thumbnail grep -i dxf, and qlmanage -t/-p against Fixtures/Sample.dxf

## Concepts
- macOS Quick Look extension
- .appex plugin
- Xcode build xcodebuild
- xcodegen project.yml
- pluginkit verification
- qlmanage thumbnail/preview
- install script

## Files
- `build/Build/Products/Release/DXF Quick Look.app`
- `build/Build/Products/Release/DXFPreview.appex`
- `build/Build/Products/Release/DXFThumbnail.appex`
- `scripts/install.sh`
- `project.yml`
- `/Users/davec/Applications/DXF Quick Look.app`
- `Fixtures/Sample.dxf`

_Importance: 5 · Confidence: 1_
