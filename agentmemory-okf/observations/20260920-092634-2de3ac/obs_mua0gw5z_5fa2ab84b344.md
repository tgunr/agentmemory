---
type: CommandRun
title: Quick Look DXF plugin testing shows plugins not registered
description: Tested thumbnail and preview generation for Fixtures/Sample.dxf on macOS
resource: agentmemory://observation/obs_mua0gw5z_5fa2ab84b344
tags: ["Quick Look extensions", "pluginkit registration", "qlmanage thumbnail preview", "NSExtensionAttributes QLSupportedContentTypes", "commandrun"]
timestamp: 2026-09-20T16:08:50.131432+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 6
confidence: 1
---
# Summary

Ran qlmanage thumbnail and preview tests against Fixtures/Sample.dxf to validate DXF Quick Look extensions. Both tests failed to produce output: thumbnail timed out, preview returned empty. pluginkit confirms the DXF extensions are not registered with the system despite Info.plist files being correctly configured with proper content types and principal classes.

## Facts
- Thumbnail test timed out after 30s (rc=124), no output directory created at /tmp/qlout7
- Preview test completed (rc=0) but reported "did not produce any preview", no output at /tmp/qlout8
- pluginkit -m shows no DXF matches registered for com.apple.quicklook.thumbnail or com.apple.quicklook.preview
- Info.plist for DXFThumbnail.appex declares QLSupportedContentTypes: com.autodesk.mac.dxf, com.autodesk.dxf with principal class DXFThumbnail.DXFThumbnailProvider
- Info.plist for DXFPreview.appex declares same content types with principal class DXFPreview.DXFPreviewProvider
- App located at $HOME/Applications/DXF Quick Look.app, working dir /Users/davec/Work/spotlights/DXF
- Command was auto-approved despite flag for delete in root path (rm -rf /tmp/qlout7 /tmp/qlout8)

## Concepts
- Quick Look extensions
- pluginkit registration
- qlmanage thumbnail preview
- NSExtensionAttributes QLSupportedContentTypes

## Files
- `/Users/davec/Work/spotlights/DXF/Fixtures/Sample.dxf`
- `$HOME/Applications/DXF Quick Look.app/Contents/PlugIns/DXFThumbnail.appex/Contents/Info.plist`
- `$HOME/Applications/DXF Quick Look.app/Contents/PlugIns/DXFPreview.appex/Contents/Info.plist`

_Importance: 6 · Confidence: 1_
