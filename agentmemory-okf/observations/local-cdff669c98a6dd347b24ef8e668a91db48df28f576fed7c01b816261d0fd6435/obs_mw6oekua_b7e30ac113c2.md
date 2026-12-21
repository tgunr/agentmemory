---
type: FileRead
title: Read DXF Quick Look install script
description: /Users/davec/Desktop/DXF/scripts/install.sh
resource: agentmemory://observation/obs_mw6oekua_b7e30ac113c2
tags: ["shell script", "Xcode build", "Quick Look extension", "codesign", "LaunchServices", "PluginKit", "UTI", "fileread"]
timestamp: 2026-11-07T17:27:12.896268+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 3
confidence: 1
---
# Summary

Read the install.sh script that builds and installs the DXF Quick Look extensions. It generates an Xcode project, builds with xcodebuild into a DerivedData path chosen to avoid codesign issues from Google Drive xattrs, installs the .app to ~/Applications, registers the app and its two .appex plugins with LaunchServices/PluginKit, and resets the Quick Look cache. It also documents a known UTI conflict with MakerLook's extensions.

## Facts
- Script builds DXFQuickLook.xcodeproj via xcodegen and builds with xcodebuild (Release config by default)
- DERIVED_DATA defaults to ~/Library/Developer/Xcode/DerivedData/DXFQuickLook to avoid FinderInfo xattrs that break codesign
- Installs DXF Quick Look.app to DEST (default ~/Applications), registers with lsregister, and registers DXFThumbnail/DXFPreview .appex plugins via pluginkit
- Resets Quick Look cache with qlmanage -r and killall quicklookd
- Notes UTI conflict with MakerLook (com.atomicgeese.dxf) and how to ignore MakerLook extensions via pluginkit -e ignore
- Script warns qlmanage -t/-p hangs on macOS 26+ for sandboxed QL extensions

## Concepts
- shell script
- Xcode build
- Quick Look extension
- codesign
- LaunchServices
- PluginKit
- UTI

## Files
- `/Users/davec/Desktop/DXF/scripts/install.sh`

_Importance: 3 · Confidence: 1_
