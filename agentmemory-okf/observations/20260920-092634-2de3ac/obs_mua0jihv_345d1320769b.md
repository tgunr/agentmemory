---
type: CommandRun
title: Installed and ad-hoc signed DXF Quick Look extensions
description: macOS terminal command copying app extensions to ~/Library/Extensions and signing them
resource: agentmemory://observation/obs_mua0jihv_345d1320769b
tags: ["macOS app extension codesigning", "~/Library/Extensions", "pluginkit", "Quick Look extensions", "拡張機能のコードサイン", "commandrun"]
timestamp: 2026-09-20T16:10:52.385248+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 5
confidence: 1
---
# Summary

The command copied two DXF Quick Look app extension bundles into the user's ~/Library/Extensions directory and applied ad-hoc code signatures to both with runtime options. Despite successful copying and signing, pluginkit did not list any DXF extensions, indicating the extensions may not be properly registered or activated in the system extension database.

## Facts
- Copied DXFThumbnail.appex and DXFPreview.appex from ~/Applications/DXF Quick Look.app/Contents/PlugIns/ to ~/Library/Extensions/
- Both extensions were codesigned with ad-hoc signature using: codesign --sign - --force --options runtime --timestamp=none
- codesign output showed "replacing existing signature" for both files
- pluginkit -m grep for "dxf" returned no matches ("no dxf in pluginkit")
- Command exit code was 0

## Concepts
- macOS app extension codesigning
- ~/Library/Extensions
- pluginkit
- Quick Look extensions
- 拡張機能のコードサイン

## Files
- `~/Library/Extensions/DXFThumbnail.appex`
- `~/Library/Extensions/DXFPreview.appex`
- `~/Applications/DXF Quick Look.app/Contents/PlugIns/DXFThumbnail.appex`
- `~/Applications/DXF Quick Look.app/Contents/PlugIns/DXFPreview.appex`

_Importance: 5 · Confidence: 1_
