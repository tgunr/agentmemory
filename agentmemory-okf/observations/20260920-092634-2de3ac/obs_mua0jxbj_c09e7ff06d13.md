---
type: CommandRun
title: macOS pluginkit reports DXF Quick Look extensions not registered
description: Diagnostic command run by user davec on 2026-09-20
resource: agentmemory://observation/obs_mua0jxbj_c09e7ff06d13
tags: ["macOS pluginkit", "Quick Look extensions", "app extension registration", "bundle identifier", "commandrun"]
timestamp: 2026-09-20T16:11:11.597794+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 5
confidence: 1
---
# Summary

Investigation into missing DXF Quick Look thumbnail/preview extensions found that pluginkit cannot locate either extension bundle or their bundle identifiers in the user domain. Both app extension paths and explicit bundle ID registration attempts returned no matches, indicating the Quick Look extensions are unregistered or invisible to the system extension framework.

## Facts
- Command checked QLPlugInDispatch.framework, SystemMigration, /var/db, and shared file list directories
- pluginkit -m -v on $HOME/Applications/DXF Quick Look.app/Contents/PlugIns/DXFThumbnail.appex returned "(no matches)"
- pluginkit -m -v on $HOME/Applications/DXF Quick Look.app/Contents/PlugIns/DXFPreview.appex returned "(no matches)"
- pluginkit -e 1 -i com.davec.DXFQuickLook.Thumbnail returned "(no matches)"
- pluginkit -e 1 -i com.davec.DXFQuickLook.Preview returned "(no matches)"
- pluginkit -m -v -i com.davec.DXFQuickLook.Thumbnail returned "(no matches)"
- pluginkit -m -v -i com.davec.DXFQuickLook.Preview returned "(no matches)"
- Extension registry listing under ~/Library/Application Support/com.apple.sharedfilelist/ showed unrelated sfl3/sfl4 files for other apps

## Concepts
- macOS pluginkit
- Quick Look extensions
- app extension registration
- bundle identifier

## Files
- `/Library/Apple/System/Library/PrivateFrameworks/QLPlugInDispatch.framework/`
- `/Library/SystemMigration/`
- `/var/db/`
- `~/Library/Application Support/com.apple.sharedfilelist/com.apple.LSSharedFileList.ApplicationRecentDocuments/`
- `$HOME/Applications/DXF Quick Look.app/Contents/PlugIns/DXFThumbnail.appex`
- `$HOME/Applications/DXF Quick Look.app/Contents/PlugIns/DXFPreview.appex`

_Importance: 5 · Confidence: 1_
