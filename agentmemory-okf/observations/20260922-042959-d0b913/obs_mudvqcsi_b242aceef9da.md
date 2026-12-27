---
type: CommandRun
title: Listed OpenWarp.app PlugIns and MacOS directories
description: terminal command inspected OpenWarp app bundle contents
resource: agentmemory://observation/obs_mudvqcsi_b242aceef9da
tags: ["macOS app bundle", "OpenWarp", "WarpDockTilePlugin", "commandrun"]
timestamp: 2026-09-23T09:07:18.206573+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 2
confidence: 1
---
# Summary

A terminal command listed the contents of OpenWarp.app's PlugIns and MacOS directories. The PlugIns folder holds a WarpDockTilePlugin, while MacOS contains the main warp-oss binary (~338MB). This confirms the app bundle structure for the OpenWarp application on macOS.

## Facts
- PlugIns directory contains WarpDockTilePlugin.docktileplugin
- MacOS directory contains warp-oss executable (338,150,688 bytes)
- Both directories owned by user davec, group admin, dated May 18
- Command exit code was 0 with no error output

## Concepts
- macOS app bundle
- OpenWarp
- WarpDockTilePlugin

## Files
- `/Applications/OpenWarp.app/Contents/PlugIns/WarpDockTilePlugin.docktileplugin`
- `/Applications/OpenWarp.app/Contents/MacOS/warp-oss`

_Importance: 2 · Confidence: 1_
