---
type: CommandRun
title: Verify QuickLook Plugin Swap for DXF Thumbnails
description: A/B testing plugin activation for DXF file previews
resource: agentmemory://observation/obs_mw6nkr13_c9d1a8522ab1
tags: ["macOS QuickLook", "pluginkit", "DXF thumbnail generation", "A/B testing plugins", "commandrun"]
timestamp: 2026-11-07T17:04:01.236737+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 5
confidence: 1
---
# Summary

The user performed a controlled swap of QuickLook plugins to switch DXF thumbnail generation from 'DXF Quick Look' to 'MakerLook'. The command verified the plugin status via pluginkit and attempted to generate a preview for a local DXF file.

## Facts
- Disabled 'com.davec.DXFQuickLook2.Thumbnail' using pluginkit
- Enabled 'com.atomicgeese.makerlook.Thumbnail' and 'com.atomicgeese.makerlook.Preview'
- Tested preview generation on '/Users/davec/Desktop/1.dxf' using qlmanage
- Used /tmp/qlmk as the output destination for the test thumbnail

## Concepts
- macOS QuickLook
- pluginkit
- DXF thumbnail generation
- A/B testing plugins

## Files
- `/Users/davec/Desktop/1.dxf`
- `/tmp/qlmk`

_Importance: 5 · Confidence: 1_
