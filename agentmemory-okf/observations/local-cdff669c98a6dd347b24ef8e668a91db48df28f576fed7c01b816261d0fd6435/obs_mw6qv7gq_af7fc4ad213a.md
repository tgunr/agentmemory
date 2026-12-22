---
type: CommandRun
title: Check DXF and MakerLook Quick Look extensions status
description: pluginkit output shows DXF Quick Look 2 enabled, MakerLook disabled
resource: agentmemory://observation/obs_mw6qv7gq_af7fc4ad213a
tags: ["Quick Look extensions", "pluginkit", "macOS appex", "DXFQuickLook2", "MakerLook", "commandrun"]
timestamp: 2026-11-07T18:36:07.940235+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 5
confidence: 1
---
# Summary

Investigated which Quick Look extensions handle DXF and Maker files by querying pluginkit and system logs. DXF Quick Look 2 (davec) is currently enabled with both Thumbnail and Preview components, while MakerLook (atomicgeese) 1.1.4 has both components disabled. The DXF extension was just registered minutes before the check, suggesting it may have been newly installed or re-enabled.

## Facts
- com.davec.DXFQuickLook2.Thumbnail(1.0) is enabled (+) at /Users/davec/Applications/DXF Quick Look.app/Contents/PlugIns/DXFThumbnail.appex
- com.davec.DXFQuickLook2.Preview(1.0) is enabled (+) at /Users/davec/Applications/DXF Quick Look.app/Contents/PlugIns/DXFPreview.appex
- com.atomicgeese.makerlook.Thumbnail(1.1.4) is disabled (-) at /Applications/MakerLook.app/Contents/PlugIns/MakerLookThumbnail.appex
- com.atomicgeese.makerlook.Preview(1.1.4) is disabled (-) at /Applications/MakerLook.app/Contents/PlugIns/MakerLookPreview.appex
- DXF Quick Look extensions were registered 2026-11-07 18:24:57 UTC (recently)
- MakerLook extensions were registered 2026-10-28 20:12:53 UTC
- No quicklookd subsystem log entries matched dxf/extension/preview in last 90s
- Running appex processes are system extensions, not DXF/MakerLook QL extensions

## Concepts
- Quick Look extensions
- pluginkit
- macOS appex
- DXFQuickLook2
- MakerLook

## Files
- `/Users/davec/Applications/DXF Quick Look.app/Contents/PlugIns/DXFThumbnail.appex`
- `/Users/davec/Applications/DXF Quick Look.app/Contents/PlugIns/DXFPreview.appex`
- `/Applications/MakerLook.app/Contents/PlugIns/MakerLookThumbnail.appex`
- `/Applications/MakerLook.app/Contents/PlugIns/MakerLookPreview.appex`

_Importance: 5 · Confidence: 1_
