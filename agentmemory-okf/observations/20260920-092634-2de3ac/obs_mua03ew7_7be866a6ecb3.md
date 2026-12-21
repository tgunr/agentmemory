---
type: CommandRun
title: Diagnosed DXF Quick Look extension UTI and launch failure
description: macOS Quick Look thumbnail extension troubleshooting in /Users/davec/Work/spotlights/DXF
resource: agentmemory://observation/obs_mua03ew7_7be866a6ecb3
tags: ["Quick Look extension", "UTI", "XPC service", "qlmanage", "commandrun"]
timestamp: 2026-09-20T15:58:21.218374+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 5
confidence: 1
---
# Summary

Ran diagnostics to determine why the DXF Quick Look extension isn't generating thumbnails. Confirmed the file UTI is com.autodesk.mac.dxf. Attempted to launch the extension binary directly, which is impossible because XPC services cannot be executed standalone. Started qlmanage verbose thumbnail generation but the output was cut off, so the root cause remains undetermined.

## Facts
- Sample.dxf UTI is com.autodesk.mac.dxf, inheriting from public.data and public.item
- Direct launch of DXFThumbnail.appex executable failed: XPC Service cannot be run directly, exit code 134 (Abort trap: 6)
- qlmanage -t -s 128 verbose test was initiated with 60s timeout but output was truncated/empty in captured result
- Target app: $HOME/Applications/DXF Quick Look.app, extension at Contents/PlugIns/DXFThumbnail.appex

## Concepts
- Quick Look extension
- UTI
- XPC service
- qlmanage

## Files
- `/Users/davec/Work/spotlights/DXF/Fixtures/Sample.dxf`
- `$HOME/Applications/DXF Quick Look.app/Contents/PlugIns/DXFThumbnail.appex/Contents/MacOS/DXFThumbnail`

_Importance: 5 · Confidence: 1_
