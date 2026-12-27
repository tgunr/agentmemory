---
type: CommandRun
title: Checked Quick Look plugin status for DXF and MakerLook
description: macOS pluginkit query for DXF/makerlook Quick Look extensions
resource: agentmemory://observation/obs_mw6mlulb_454fdab51ad5
tags: ["macOS Quick Look plugins", "pluginkit", "Quick Look extension status", "commandrun"]
timestamp: 2026-11-07T16:36:52.893086+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 3
confidence: 1
---
# Summary

Ran pluginkit to inspect installed Quick Look plugins matching DXF or makerlook. MakerLook Thumbnail and Preview plugins are both disabled, while DXFQuickLook2 Thumbnail and Preview plugins are enabled. This reveals which Quick Look generators are active for DXF file previewing on the system.

## Facts
- com.atomicgeese.makerlook.Thumbnail(1.1.4) is disabled (-) at /Applications/MakerLook.app/Contents/PlugIns/MakerLookThumbnail.appex
- com.atomicgeese.makerlook.Preview(1.1.4) is disabled (-) at /Applications/MakerLook.app/Contents/PlugIns/MakerLookPreview.appex
- com.davec.DXFQuickLook2.Thumbnail(1.0) is enabled at /Users/davec/Applications/DXF Quick Look.app/Contents/PlugIns/DXFThumbnail.appex
- com.davec.DXFQuickLook2.Preview(1.0) is enabled at /Users/davec/Applications/DXF Quick Look.app/Contents/PlugIns/DXFPreview.appex
- MakerLook version 1.1.4 registered 2026-10-28; DXFQuickLook2 version 1.0 registered 2026-09-27

## Concepts
- macOS Quick Look plugins
- pluginkit
- Quick Look extension status

## Files
- `/Applications/MakerLook.app/Contents/PlugIns/MakerLookThumbnail.appex`
- `/Applications/MakerLook.app/Contents/PlugIns/MakerLookPreview.appex`
- `/Users/davec/Applications/DXF Quick Look.app/Contents/PlugIns/DXFThumbnail.appex`
- `/Users/davec/Applications/DXF Quick Look.app/Contents/PlugIns/DXFPreview.appex`

_Importance: 3 · Confidence: 1_
