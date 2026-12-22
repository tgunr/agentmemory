---
type: CommandRun
title: Installed DXF Quick Look app and registered Quick Look plugins
description: Terminal command copied built app to ~/Applications and registered app extensions
resource: agentmemory://observation/obs_mw6qguas_f6d80c9ce02c
tags: ["macOS Quick Look plugin installation", "pluginkit app extension registration", "lsregister LaunchServices registration", "qlmanage QuickLook cache reset", "commandrun"]
timestamp: 2026-11-07T18:24:57.688526+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 5
confidence: 1
---
# Summary

A shell command deployed a freshly built DXF Quick Look application from Xcode DerivedData into the user's Applications folder, registered its two Quick Look app extensions with pluginkit, refreshed LaunchServices and QuickLook caches, and verified the preview extension links against QuickLookUI frameworks. All operations completed successfully with exit code 0.

## Facts
- Copied DXF Quick Look.app from Xcode DerivedData Release build to $HOME/Applications after removing any existing copy
- lsregister returned rc=0 for the installed app
- pluginkit registered DXFPreview.appex (rc=0) and DXFThumbnail.appex (rc=0)
- Restarted QuickLook services via qlmanage -r, qlmanage -r cache, killall quicklookd, and killall -9 for DXFPreview/DXFThumbnail
- DXFPreview binary links against QuickLookUI.framework and libswiftQuickLookUI.dylib
- PlugIns directory contains DXFPreview.appex and DXFThumbnail.appex owned by user davec, group staff

## Concepts
- macOS Quick Look plugin installation
- pluginkit app extension registration
- lsregister LaunchServices registration
- qlmanage QuickLook cache reset

## Files
- `$HOME/Library/Developer/Xcode/DerivedData/DXFQuickLook/Build/Products/Release/DXF Quick Look.app`
- `$HOME/Applications/DXF Quick Look.app`
- `$HOME/Applications/DXF Quick Look.app/Contents/PlugIns/DXFPreview.appex`
- `$HOME/Applications/DXF Quick Look.app/Contents/PlugIns/DXFThumbnail.appex`
- `/System/Library/Frameworks/CoreServices.framework/Frameworks/LaunchServices.framework/Support/lsregister`

_Importance: 5 · Confidence: 1_
