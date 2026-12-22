---
type: CommandRun
title: Explore MakerLook.app bundle structure via terminal
description: Listed directories and property list files inside /Applications/MakerLook.app
resource: agentmemory://observation/obs_muh32tz0_e4d17a44ba43
tags: ["macOS app bundle", "app extension (.appex)", "Quick Look plugin", "Info.plist", "commandrun"]
timestamp: 2026-09-25T14:56:16.184743+00:00
source: agentmemory
session_id: 20260925_095139_830bf9
importance: 3
confidence: 1
---
# Summary

A terminal find command was run to inspect the MakerLook.app macOS application bundle structure. The output revealed a standard app bundle layout with PlugIns containing two app extensions (thumbnail and preview Quick Look generators) and a core bundle in Resources, indicating MakerLook is likely a Quick Look plugin for previewing MakerLook files.

## Facts
- Command found 10 entries under /Applications/MakerLook.app with maxdepth 3
- Directory structure includes Contents/_CodeSignature, Contents/_MASReceipt, Contents/MacOS, Contents/PlugIns, Contents/Resources
- PlugIns directory contains MakerLookThumbnail.appex and MakerLookPreview.appex app extensions
- Resources directory contains MakerLookCore_MakerLookCore.bundle
- Info.plist found at Contents/Info.plist

## Concepts
- macOS app bundle
- app extension (.appex)
- Quick Look plugin
- Info.plist

## Files
- `/Applications/MakerLook.app`
- `/Applications/MakerLook.app/Contents/Info.plist`
- `/Applications/MakerLook.app/Contents/PlugIns/MakerLookThumbnail.appex`
- `/Applications/MakerLook.app/Contents/PlugIns/MakerLookPreview.appex`
- `/Applications/MakerLook.app/Contents/Resources/MakerLookCore_MakerLookCore.bundle`

_Importance: 3 · Confidence: 1_
