---
type: CommandRun
title: DXF QuickLook thumbnail generation test timed out
description: macOS QuickLook diagnostics for Fixtures/Sample.dxf
resource: agentmemory://observation/obs_mua05auj_3e3024dade0b
tags: ["QuickLook", "thumbnail generation", "DXF", "qlmanage", "pluginkit", "macOS", "commandrun"]
timestamp: 2026-09-20T15:59:49.288699+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 5
confidence: 1
---
# Summary

Diagnostic command attempted to flush QuickLook caches and generate a 128px thumbnail of a DXF file using qlmanage. No DXF QuickLook plugins are registered, and the thumbnail generation timed out after 30 seconds, producing an empty output directory. This indicates DXF preview/thumbnail support is not working on this system.

## Facts
- Command ran in /Users/davec/Work/spotlights/DXF targeting Fixtures/Sample.dxf
- pluginkit -c is invalid; correct usage is pluginkit -m [-ADv] [-p protocol] [-i identifier]
- pluginkit -m for com.apple.quicklook.thumbnail and com.apple.quicklook.preview returned no DXF matches
- qlmanage -t -s 128 -o /tmp/qlout3 Fixtures/Sample.dxf timed out after 30 seconds (exit=124)
- /tmp/qlout3 directory is empty, confirming no thumbnail was generated
- qlmanage -r and qlmanage -r cache successfully reset quicklookd

## Concepts
- QuickLook
- thumbnail generation
- DXF
- qlmanage
- pluginkit
- macOS

## Files
- `/Users/davec/Work/spotlights/DXF/Fixtures/Sample.dxf`
- `/tmp/qlout3`

_Importance: 5 · Confidence: 1_
