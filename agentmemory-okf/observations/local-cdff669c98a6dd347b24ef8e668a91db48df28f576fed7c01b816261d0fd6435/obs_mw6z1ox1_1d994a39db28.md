---
type: CommandRun
title: QuickLook plugin registration status for MakerLook and DXFQuickLook2
description: pluginkit listing and ThumbnailsAgent launch log inspection
resource: agentmemory://observation/obs_mw6z1ox1_1d994a39db28
tags: ["QuickLook plugin registration", "pluginkit", "macOS extension conflict", "ThumbnailsAgent", "commandrun"]
timestamp: 2026-11-07T22:25:07.426619+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 5
confidence: 1
---
# Summary

Inspected pluginkit registration state and recent ThumbnailsAgent launch logs. MakerLook's two QuickLook extensions are disabled while DXF Quick Look 2's are enabled, yet the system log shows ThumbnailsAgent still launching MakerLook's thumbnail extension alongside DXFQuickLook2's, suggesting a registration conflict or stale cache. This matters for diagnosing which extension handles DXF file previews.

## Facts
- MakerLook Thumbnail (com.atomicgeese.makerlook.Thumbnail, v1.1.4) is disabled (-), located at /Applications/MakerLook.app/Contents/PlugIns/MakerLookThumbnail.appex
- MakerLook Preview (com.atomicgeese.makerlook.Preview, v1.1.4) is disabled (-), located at /Applications/MakerLook.app/Contents/PlugIns/MakerLookPreview.appex
- DXF Quick Look Preview (com.davec.DXFQuickLook2.Preview, v1.0) is enabled (+), located at /Users/davec/Applications/DXF Quick Look.app/Contents/PlugIns/DXFPreview.appex
- DXF Quick Look Thumbnail (com.davec.DXFQuickLook2.Thumbnail, v1.0) is enabled (+), located at /Users/davec/Applications/DXF Quick Look.app/Contents/PlugIns/DXFThumbnail.appex
- Recent ThumbnailsAgent logs show launches of both com.atomicgeese.makerlook.Thumbnail and com.davec.DXFQuickLook2.Thumbnail, indicating both extensions are still being invoked despite MakerLook being marked disabled
- DXFQuickLook2 plugins were registered at 2026-11-07 22:24:52, MakerLook at 2026-10-28 20:12:53

## Concepts
- QuickLook plugin registration
- pluginkit
- macOS extension conflict
- ThumbnailsAgent

## Files
- `/Applications/MakerLook.app/Contents/PlugIns/MakerLookThumbnail.appex`
- `/Applications/MakerLook.app/Contents/PlugIns/MakerLookPreview.appex`
- `/Users/davec/Applications/DXF Quick Look.app/Contents/PlugIns/DXFPreview.appex`
- `/Users/davec/Applications/DXF Quick Look.app/Contents/PlugIns/DXFThumbnail.appex`

_Importance: 5 · Confidence: 1_
