---
type: CommandRun
title: macOS Quick Look plug-in state inspected after logging reset
description: Terminal command reconfigured logging subsystems and listed registered Quick Look plug-ins via pluginkit
resource: agentmemory://observation/obs_mw6poznu_21b847c528a1
tags: ["macOS Quick Look plug-ins", "pluginkit plug-in registration", "macOS logging subsystem configuration", "commandrun"]
timestamp: 2026-11-07T18:03:18.277942+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 5
confidence: 1
---
# Summary

An admin ran a terminal command to reset macOS logging configuration for QuickLook and XPC subsystems, remove related preference plists, restart logd, and query pluginkit for Quick Look plug-ins matching DXF or Maker. The output confirms DXFQuickLook2 plug-ins are registered and active while MakerLook plug-ins are present but disabled, which is relevant for diagnosing Quick Look thumbnail and preview generation issues.

## Facts
- Logging subsystems com.apple.quicklook and com.apple.xpc set to level:default,persist:default
- Removed plist files for Foundation, ViewBridge, quicklook, extensionkit logging subsystems and restarted logd
- com.davec.DXFQuickLook2 Thumbnail and Preview plug-ins are active (+) at /Users/davec/Applications/DXF Quick Look.app
- com.atomicgeese.makerlook Thumbnail and Preview plug-ins are disabled (-) at /Applications/MakerLook.app
- Remaining logging subsystem plists include WebBookmarks, WebInspector, WiFiManager, Instruments, eapol, xpc

## Concepts
- macOS Quick Look plug-ins
- pluginkit plug-in registration
- macOS logging subsystem configuration

## Files
- `/Library/Preferences/Logging/Subsystems/`
- `/Users/davec/Applications/DXF Quick Look.app/Contents/PlugIns/DXFThumbnail.appex`
- `/Users/davec/Applications/DXF Quick Look.app/Contents/PlugIns/DXFPreview.appex`
- `/Applications/MakerLook.app/Contents/PlugIns/MakerLookThumbnail.appex`
- `/Applications/MakerLook.app/Contents/PlugIns/MakerLookPreview.appex`

_Importance: 5 · Confidence: 1_
