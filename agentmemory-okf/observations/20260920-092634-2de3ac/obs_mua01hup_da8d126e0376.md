---
type: CommandRun
title: Inspected DXF Quick Look appex entitlements and pluginkit registrations
description: Terminal check of DXF Quick Look thumbnail and preview extensions on macOS
resource: agentmemory://observation/obs_mua01hup_da8d126e0376
tags: ["Quick Look extensions", "macOS code signing entitlements", "pluginkit plugin registry", "appex bundles", "commandrun"]
timestamp: 2026-09-20T15:56:51.741315+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 4
confidence: 1
---
# Summary

A terminal diagnostic inspected the entitlements and Quick Look plugin registration for DXF Quick Look's thumbnail and preview app extensions. Both extension bundles only include get-task-allow, and the pluginkit searches for DXF returned no matching plugin listing lines, which may indicate the plugins were not listed by those bundle identifiers or the grep found no matches.

## Facts
- codesign -d --entitlements :- showed DXFThumbnail.appex executable at /Users/davec/Applications/DXF Quick Look.app/Contents/PlugIns/DXFThumbnail.appex/Contents/MacOS/DXFThumbnail
- DXFThumbnail.appex entitlements contained only com.apple.security.get-task-allow set to true
- codesign -d --entitlements :- showed DXFPreview.appex executable at /Users/davec/Applications/DXF Quick Look.app/Contents/PlugIns/DXFPreview.appex/Contents/MacOS/DXFPreview
- DXFPreview.appex entitlements contained only com.apple.security.get-task-allow set to true
- pluginkit -m -A -D -p com.apple.quicklook.thumbnail and pluginkit -m -A -D -p com.apple.quicklook.preview, filtered with grep -i -A2 dxf, produced no DXF matching lines

## Concepts
- Quick Look extensions
- macOS code signing entitlements
- pluginkit plugin registry
- appex bundles

## Files
- `/Users/davec/Applications/DXF Quick Look.app/Contents/PlugIns/DXFThumbnail.appex`
- `/Users/davec/Applications/DXF Quick Look.app/Contents/PlugIns/DXFPreview.appex`

_Importance: 4 · Confidence: 1_
