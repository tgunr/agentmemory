---
type: file_write
title: Created DXF Quick Look uninstall script
description: Shell script removes Quick Look extensions and resets cache
resource: agentmemory://observation/obs_mu9zi556_03eeb065ef45
tags: ["macOS Quick Look", "shell script", "pluginkit", "qlmanage cache reset", "file_write"]
timestamp: 2026-09-20T15:41:48.808424+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 4
confidence: 1
---
# Summary

A uninstall script was created for the DXF Quick Look macOS extension. It removes both bundled Quick Look plugins, deletes the app, and clears Quick Look caches/processes so changes take effect.

## Facts
- Wrote 561 bytes to /Users/davec/Work/spotlights/DXF/scripts/uninstall.sh and verified the write.
- Script sets DEST default to $HOME/Applications and targets DXF Quick Look.app.
- Removes DXFThumbnail and DXFPreview appex plugins via pluginkit -r, then deletes the app bundle.
- Resets Quick Look with qlmanage -r and qlmanage -r cache, and kills quicklookd.
- dirs_created was true; lint was skipped because no linter exists for .sh files.

## Concepts
- macOS Quick Look
- shell script
- pluginkit
- qlmanage cache reset

## Files
- `/Users/davec/Work/spotlights/DXF/scripts/uninstall.sh`

_Importance: 4 · Confidence: 1_
