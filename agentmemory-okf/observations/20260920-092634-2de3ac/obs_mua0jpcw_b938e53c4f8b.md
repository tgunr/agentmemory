---
type: CommandRun
title: Verified Quick Look appex registration status for DXF app
description: Compared against working Suspicious Package extension and checked pluginkit registration
resource: agentmemory://observation/obs_mua0jpcw_b938e53c4f8b
tags: ["Quick Look extensions", "pluginkit appex registration", "macOS app extensions", "CFBundleIdentifier", "拡張機能登録", "commandrun"]
timestamp: 2026-09-20T16:11:01.276988+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 5
confidence: 1
---
# Summary

Ran a diagnostic command to confirm Quick Look extension registration. Suspicious Package's appex serves as a working reference with proper NSExtension point com.apple.quicklook.preview. The DXF Quick Look app's thumbnail and preview appexes are not registered in pluginkit at all, indicating they are missing from the system's extension database.

## Facts
- SuspiciousPackagePreviewExtension.appex Info.plist shows bundle ID com.mothersruin.SuspiciousPackageApp.QLPreview, version 4.8, build 1457, macOS 26.2 SDK, Xcode 26.3.0
- pluginkit -m lists registered extensions including app.diagrams.DiagramsMac-setapp.QuickLookThumbnailExtension, com.vectric.spark.v1.0.Preview, app.judo.Judo extensions, and com.mothersruin.SuspiciousPackageApp.QLPreview
- Direct pluginkit checks for $APP/Contents/PlugIns/DXFThumbnail.appex and DXFPreview.appex both returned no matches, meaning they are not registered
- The command targeted $HOME/Applications/DXF Quick Look.app

## Concepts
- Quick Look extensions
- pluginkit appex registration
- macOS app extensions
- CFBundleIdentifier
- 拡張機能登録

## Files
- `/Applications/Suspicious Package.app/Contents/PlugIns/SuspiciousPackagePreviewExtension.appex/Contents/Info.plist`
- `$HOME/Applications/DXF Quick Look.app/Contents/PlugIns/DXFThumbnail.appex`
- `$HOME/Applications/DXF Quick Look.app/Contents/PlugIns/DXFPreview.appex`

_Importance: 5 · Confidence: 1_
