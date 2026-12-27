---
type: CommandRun
title: Test DXF thumbnail generation after removing MakerLook plug-ins
description: Verified DXF Quick Look plug-ins active and thumbnail generation succeeded
resource: agentmemory://observation/obs_mw6z2r5g_21c4ccd3c870
tags: ["QuickLook", "thumbnail generation", "DXF", "pluginkit", "macOS plug-ins", "commandrun"]
timestamp: 2026-11-07T22:25:56.975322+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 5
confidence: 1
---
# Summary

After removing the MakerLook plug-ins, the system fell back to the DXF Quick Look plug-ins. Thumbnail generation for a DXF file succeeded, producing a 1024x1024 PNG, and the ThumbnailsAgent logs confirm the DXF Quick Look thumbnail bundle was invoked.

## Facts
- Removed MakerLookThumbnail.appex and MakerLookPreview.appex via pluginkit -r
- Killed pkd and com.apple.quicklook.ThumbnailsAgent before retesting
- Active plug-ins after removal: com.davec.DXFQuickLook2.Preview and com.davec.DXFQuickLook2.Thumbnail from /Users/davec/Applications/DXF Quick Look.app
- Copied /Volumes/design/DXF/23.dxf (fallback /Volumes/design/DXF/29.dxf) to /tmp/fresh23.dxf
- Thumbnail generation succeeded: /tmp/fresh23.dxf type=2 size=1024x1024 → fresh23-thumb.png
- ThumbnailsAgent log shows 2 bundleID entries for com.davec.DXFQuickLook2.Thumbnail

## Concepts
- QuickLook
- thumbnail generation
- DXF
- pluginkit
- macOS plug-ins

## Files
- `/tmp/fresh23.dxf`
- `/tmp/thumbs7`
- `/tmp/qlthumb2`
- `/Volumes/design/DXF/23.dxf`

_Importance: 5 · Confidence: 1_
