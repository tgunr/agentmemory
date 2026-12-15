---
type: CommandRun
title: Register CAD Quick Look plugins
description: Re-registering DXF QuickLook extensions via lsregister and pluginkit
resource: agentmemory://observation/obs_mw9gzeqj_c9055f968055
tags: ["macOS QuickLook", "pluginkit", "appex bundle", "DXF QuickLook", "commandrun"]
timestamp: 2026-11-09T16:22:46.360197+00:00
source: agentmemory
session_id: local-1f28301d1d21594964207a1d5d9d73553a3bf4f15d6662387568057a6f54f82b
importance: 5
confidence: 1
---
# Summary

The command re-registered the DXF QuickLook plugins for the CAD Quick Look application and cleared the QuickLook cache. This ensures the system correctly recognizes the appex bundles for generating DXF previews and thumbnails.

## Facts
- Used lsregister to register the 'CAD Quick Look.app' bundle.
- Manually enabled DXFThumbnail.appex and DXFPreview.appex using pluginkit.
- Restarted QuickLook services via qlmanage -r and killall quicklookd.
- Verified registration of com.davec.DXFQuickLook2.Preview and com.davec.DXFQuickLook2.Thumbnail.

## Concepts
- macOS QuickLook
- pluginkit
- appex bundle
- DXF QuickLook

## Files
- `~/Applications/CAD Quick Look.app/Contents/PlugIns/DXFThumbnail.appex`
- `~/Applications/CAD Quick Look.app/Contents/PlugIns/DXFPreview.appex`

_Importance: 5 · Confidence: 1_
