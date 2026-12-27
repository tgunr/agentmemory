---
type: CommandRun
title: Generated DXF thumbnail and inspected QuickLook extension launches
description: Test used /tmp/qlthumb2 on a copied DXF after ignoring MakerLook extensions and restarting QuickLook thumbnail agents
resource: agentmemory://observation/obs_mw6ywhxm_cfd4dfa61c60
tags: ["QuickLook thumbnail extension", "pluginkit", "DXF", "ThumbnailsAgent", "MD5 checksum", "commandrun"]
timestamp: 2026-11-07T22:21:05.095319+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 5
confidence: 1
---
# Summary

The terminal test generated a 1024x1024 DXF thumbnail and inspected QuickLook logs to see which thumbnail extension was launched. Both MakerLook and DXF Quick Look extensions appeared in the logs, with DXF Quick Look launching later. The generated thumbnail MD5 provides a stable fingerprint for comparison.

## Facts
- Copied /Volumes/design/DXF/9.dxf to /tmp/fresh9.dxf, falling back to /Volumes/design/DXF/7.dxf if needed.
- Ran /tmp/qlthumb2 /tmp/thumbs3 /tmp/fresh9.dxf with a 90-second timeout; output was OK /tmp/fresh9.dxf type=2 size=1024x1024 → fresh9-thumb.png.
- QuickLook logs showed com.atomicgeese.makerlook.Thumbnail launched at 2026-11-07 16:20:11 with PID 18037 from /Applications/MakerLook.app/Contents/PlugIns/MakerLookThumbnail.appex.
- A second log entry at 2026-11-07 16:21:03 showed com.davec.DXFQuickLook2.Thumbnail launched with PID 43472 from /Users/davec/Applications/DXF Quick Look.app/Contents/PlugIns/DXFThumbnail.appex.
- MD5 of /tmp/thumbs3/fresh9-thumb.png is 431b28b418b0ea5c37393c84c1edbed8.
- Command also ignored com.atomicgeese.makerlook.Thumbnail and com.atomicgeese.makerlook.Preview, killed pkd and com.apple.quicklook.ThumbnailsAgent, and slept 3 seconds before generation.

## Concepts
- QuickLook thumbnail extension
- pluginkit
- DXF
- ThumbnailsAgent
- MD5 checksum

## Files
- `/tmp/fresh9.dxf`
- `/tmp/thumbs3/fresh9-thumb.png`
- `/tmp/qlthumb2`
- `/Volumes/design/DXF/9.dxf`
- `/Volumes/design/DXF/7.dxf`

_Importance: 5 · Confidence: 1_
