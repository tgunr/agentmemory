---
type: CommandRun
title: Inspect DXF Quick Look plugin registration
description: Running lsregister to dump service information
resource: agentmemory://observation/obs_mujwefcm_eb2680805d44
tags: ["Launch Services", "Quick Look plugin", "appex extension", "lsregister", "commandrun"]
timestamp: 2026-09-27T14:12:38.323Z
source: agentmemory
session_id: ses_f1cf7dc74ffezw8zCokJXOYP6n
importance: 4
confidence: 1
---
# Summary

The user is attempting to verify the registration status and metadata of the DXF Quick Look thumbnail extension within the system's Launch Services database. This is likely to debug why the thumbnail plugin might not be appearing or functioning correctly.

## Facts
- Command uses lsregister to dump the Launch Services database
- Filters for DXFThumbnail.appex located at DXFQuickLook/Build/Products/Release/DXF Quick Look.app/Contents/PlugIns/DXFThumbnail.appex
- Limits output to 26 lines following the match

## Concepts
- Launch Services
- Quick Look plugin
- appex extension
- lsregister

## Files
- `DXFQuickLook/Build/Products/Release/DXF Quick Look.app/Contents/PlugIns/DXFThumbnail.appex`

_Importance: 4 · Confidence: 1_
