---
type: CommandRun
title: pluginkit enable failed for DXF Quick Look extensions
description: Attempted to register DXFThumbnail.appex and DXFPreview.appex via pluginkit -e -p
resource: agentmemory://observation/obs_mua01v79_70a97fc4fef9
tags: ["pluginkit", "Quick Look extensions", "macOS plug-in registration", "appex", "commandrun"]
timestamp: 2026-09-20T15:57:09.042988+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 5
confidence: 1
---
# Summary

The agent tried to enable the DXF thumbnail and preview Quick Look extensions using pluginkit with the -p flag, but the command failed because the syntax for user election was invalid. No Quick Look entries were found in the user domain, indicating the extensions are not currently registered.

## Facts
- Command targeted $HOME/Applications/DXF Quick Look.app/Contents/PlugIns/DXFThumbnail.appex and DXFPreview.appex
- pluginkit -m reported 0 entries for com.apple.quicklook domain
- pluginkit -e -p com.apple.quicklook.thumbnail and -p com.apple.quicklook.preview both returned "-p: invalid user election value"
- Exit code was 1, classified as "No matches found (not an error)"

## Concepts
- pluginkit
- Quick Look extensions
- macOS plug-in registration
- appex

## Files
- `$HOME/Applications/DXF Quick Look.app/Contents/PlugIns/DXFThumbnail.appex`
- `$HOME/Applications/DXF Quick Look.app/Contents/PlugIns/DXFPreview.appex`

_Importance: 5 · Confidence: 1_
