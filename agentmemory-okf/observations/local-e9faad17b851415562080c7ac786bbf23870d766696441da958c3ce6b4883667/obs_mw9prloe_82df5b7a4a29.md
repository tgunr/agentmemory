---
type: FileRead
title: Uninstall script for DXF Quick Look extensions
description: Read /Users/davec/Desktop/DXF/scripts/uninstall.sh (28 lines, 561 bytes)
resource: agentmemory://observation/obs_mw9prloe_82df5b7a4a29
tags: ["shell script uninstall", "Quick Look extension", "pluginkit", "qlmanage", "fileread"]
timestamp: 2026-11-09T20:28:38.647846+00:00
source: agentmemory
session_id: local-e9faad17b851415562080c7ac786bbf23870d766696441da958c3ce6b4883667
importance: 3
confidence: 1
---
# Summary

Read the uninstall script that removes the DXF Quick Look extensions, unregisters their app extensions, deletes the app bundle, and resets the macOS Quick Look cache by restarting qlmanage and quicklookd.

## Facts
- Script removes DXF Quick Look.app from ${DEST:-$HOME/Applications}
- Uses set -euo pipefail; exits with error if app not installed
- Unregisters DXFThumbnail and DXFPreview app extensions via pluginkit -r
- Deletes the app bundle with rm -rf, then resets Quick Look with qlmanage -r and qlmanage -r cache
- Kills quicklookd process (ignored if not running)

## Concepts
- shell script uninstall
- Quick Look extension
- pluginkit
- qlmanage

## Files
- `/Users/davec/Desktop/DXF/scripts/uninstall.sh`

_Importance: 3 · Confidence: 1_
