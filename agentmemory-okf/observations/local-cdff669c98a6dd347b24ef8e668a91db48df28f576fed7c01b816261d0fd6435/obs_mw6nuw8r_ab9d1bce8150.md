---
type: CommandRun
title: Restore Quick Look plugin state and test HEIC preview
description: pluginkit re-enables DXF Quick Look 2, disables MakerLook; HEIC preview fails
resource: agentmemory://observation/obs_mw6nuw8r_ab9d1bce8150
tags: ["macOS Quick Look", "pluginkit", "Quick Look extensions", "qlmanage", "HEIC preview generation", "DXF thumbnail preview", "commandrun"]
timestamp: 2026-11-07T17:11:54.551483+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 5
confidence: 1
---
# Summary

The agent reverted the Quick Look plugin configuration so DXF Quick Look 2's Thumbnail and Preview extensions are enabled again and MakerLook's are disabled, confirming the resulting +/− state with pluginkit -mAv. It then attempted to generate a HEIC preview using a copy of a system desktop picture, but qlmanage reported that the file did not produce any preview, indicating no HEIC preview generator is active in this setup.

## Facts
- Restored Quick Look extension state via pluginkit -e use/ignore
- Enabled: com.davec.DXFQuickLook2.Thumbnail and com.davec.DXFQuickLook2.Preview (version 1.0), both from /Users/davec/Applications/DXF Quick Look.app/Contents/PlugIns/ (DXFThumbnail.appex, DXFPreview.appex), plus-signed in pluginkit -mAv
- Disabled (minus-signed): com.atomicgeese.makerlook.Thumbnail and com.atomicgeese.makerlook.Preview (version 1.1.4) from /Applications/MakerLook.app/Contents/PlugIns/
- HEIC test: copied a system desktop picture from /System/Library/Desktop Pictures/*.heic to /tmp/x.heic (file exists)
- qlmanage -p -o /tmp/qh /tmp/x.heic reported: "/tmp/x.heic did not produce any preview"
- Command exit code 0

## Concepts
- macOS Quick Look
- pluginkit
- Quick Look extensions
- qlmanage
- HEIC preview generation
- DXF thumbnail preview

## Files
- `/Users/davec/Applications/DXF Quick Look.app/Contents/PlugIns/DXFThumbnail.appex`
- `/Users/davec/Applications/DXF Quick Look.app/Contents/PlugIns/DXFPreview.appex`
- `/Applications/MakerLook.app/Contents/PlugIns/MakerLookThumbnail.appex`
- `/Applications/MakerLook.app/Contents/PlugIns/MakerLookPreview.appex`
- `/tmp/x.heic`

_Importance: 5 · Confidence: 1_
