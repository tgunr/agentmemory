---
type: CommandRun
title: Installed and registered DXF Quick Look app
description: Post-tool terminal command copying app to Applications and enabling Quick Look extensions
resource: agentmemory://observation/obs_mw6rtvt1_fcea66927bc8
tags: ["macOS Quick Look extension", "pluginkit", "lsregister", "QLIsDataBasedPreview", "commandrun"]
timestamp: 2026-11-07T19:03:05.780491+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 5
confidence: 1
---
# Summary

A shell command installed the DXF Quick Look app bundle into the user's Applications folder, registered it with LaunchServices, enabled its Preview and Thumbnail Quick Look extensions through pluginkit, and restarted quicklookd so the extensions become active. The command succeeded with exit code 0.

## Facts
- Copied DXF Quick Look.app from Xcode DerivedData Release build to $HOME/Applications
- PlistBuddy printed QLIsDataBasedPreview as true
- Registered app with lsregister (-f) and enabled com.davec.DXFQuickLook2.Preview and .Thumbnail via pluginkit -e use
- Restarted Quick Look via qlmanage -r and killed quicklookd, DXFPreview, DXFThumbnail
- Exit code 0; output was "copied true ready"

## Concepts
- macOS Quick Look extension
- pluginkit
- lsregister
- QLIsDataBasedPreview

## Files
- `$HOME/Applications/DXF Quick Look.app`
- `$HOME/Library/Developer/Xcode/DerivedData/DXFQuickLook/Build/Products/Release/DXF Quick Look.app`

_Importance: 5 · Confidence: 1_
