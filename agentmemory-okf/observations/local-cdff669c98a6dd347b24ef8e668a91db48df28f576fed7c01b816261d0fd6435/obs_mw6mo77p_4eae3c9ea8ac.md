---
type: CommandRun
title: qlmanage DXF preview process monitoring
description: Python script launched qlmanage on /Users/davec/Desktop/1.dxf and sampled ps for QuickLook/thumbnail processes
resource: agentmemory://observation/obs_mw6mo77p_4eae3c9ea8ac
tags: ["QuickLook", "qlmanage", "DXF thumbnail", "Quick Look plug-in", "macOS", "프리뷰 썸네일 확장", "commandrun"]
timestamp: 2026-11-07T16:38:42.562384+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 5
confidence: 1
---
# Summary

A Python script launched qlmanage to generate a QuickLook preview of a DXF file on the Desktop while repeatedly sampling ps output to capture any DXF/QuickLook/thumbnail-related processes. The output confirms the DXF Quick Look plug-in (DXFThumbnail and DXFPreview app extensions) loaded alongside Apple's quicklookd, QuickLookUIService, ThumbnailsAgent, and various built-in thumbnail extensions, indicating how macOS handles DXF preview/thumbnail generation.

## Facts
- Command ran qlmanage -p -o /tmp/qlmon /Users/davec/Desktop/1.dxf to preview a DXF file
- Observed DXFThumbnail.appex (PID 4240) and DXFPreview.appex (PID 33873) from /Users/davec/Applications/DXF Quick Look.app/Contents/PlugIns/
- System quicklookd (PID 49205), QuickLookUIService, and QuickLookThumbnailing ThumbnailsAgent processes were active
- Multiple system thumbnail extensions appeared: HydraQLThumbnailExtension, AudiovisualThumbnailExtension, PackageThumbnailExtension, WebThumbnailExtension, OfficeThumbnailExtension, TextThumbnailExtension, ImageThumbnailExtension
- Third-party thumbnailers also running: Spark.app Thumbnail.appex, QuickLook Video.app QLVideo Thumbnailer.appex
- qlmanage subprocess completed; script printed final 400 chars of its output (truncated in observation)

## Concepts
- QuickLook
- qlmanage
- DXF thumbnail
- Quick Look plug-in
- macOS
- 프리뷰 썸네일 확장

## Files
- `/Users/davec/Desktop/1.dxf`
- `/tmp/qlmon`
- `/Users/davec/Applications/DXF Quick Look.app/Contents/PlugIns/DXFThumbnail.appex`
- `/Users/davec/Applications/DXF Quick Look.app/Contents/PlugIns/DXFPreview.appex`

_Importance: 5 · Confidence: 1_
