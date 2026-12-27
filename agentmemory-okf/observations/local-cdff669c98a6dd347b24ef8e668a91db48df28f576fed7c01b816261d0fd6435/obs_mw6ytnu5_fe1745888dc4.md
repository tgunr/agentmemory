---
type: CommandRun
title: Installed and registered DXF Quick Look app and extensions
description: Terminal command copied app bundle to /Applications and enabled Quick Look plugins
resource: agentmemory://observation/obs_mw6ytnu5_fe1745888dc4
tags: ["Quick Look", "pluginkit", "LaunchServices", "app extension (.appex)", "qlmanage", "quicklookd", "commandrun"]
timestamp: 2026-11-07T22:18:52.778428+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 5
confidence: 1
---
# Summary

A shell command deployed the DXF Quick Look application from a Xcode DerivedData Release build into /Applications, registered it with LaunchServices, enabled its Quick Look preview and thumbnail app extensions via pluginkit, refreshed the Quick Look cache, and confirmed both com.davec.DXFQuickLook2 extensions are active. The recursive delete was flagged and auto-approved, and the command completed successfully.

## Facts
- Copied DXF Quick Look.app from $HOME/Library/Developer/Xcode/DerivedData/DXFQuickLook/Build/Products/Release to $HOME/Applications, replacing any existing copy
- PlugIns directory contains DXFPreview.appex and DXFThumbnail.appex
- Registered app with LaunchServices via lsregister -f
- Enabled Quick Look extensions com.davec.DXFQuickLook2.Preview(1.0) and com.davec.DXFQuickLook2.Thumbnail(1.0) via pluginkit -e use
- Restarted quicklookd and refreshed qlmanage cache
- Verification shows both extensions active (+) at /Users/davec/Applications/DXF Quick Look.app/Contents/PlugIns
- Command was flagged for recursive delete (rm -rf) and auto-approved by smart approval; exit code 0

## Concepts
- Quick Look
- pluginkit
- LaunchServices
- app extension (.appex)
- qlmanage
- quicklookd

## Files
- `$HOME/Library/Developer/Xcode/DerivedData/DXFQuickLook/Build/Products/Release/DXF Quick Look.app`
- `$HOME/Applications/DXF Quick Look.app`
- `/System/Library/Frameworks/CoreServices.framework/Frameworks/LaunchServices.framework/Support/lsregister`

_Importance: 5 · Confidence: 1_
