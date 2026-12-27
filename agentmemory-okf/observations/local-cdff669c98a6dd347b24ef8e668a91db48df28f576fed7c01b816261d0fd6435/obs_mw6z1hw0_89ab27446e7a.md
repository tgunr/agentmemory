---
type: discovery
title: Build succeeded but ThumbnailsAgent still uses old makerlook plugin
description: DXFQuickLook build & install ran; thumbnail generation succeeded, but wrong plugin is active
resource: agentmemory://observation/obs_mw6z1hw0_89ab27446e7a
tags: ["QuickLook plugin registration", "pluginkit enable/disable", "ThumbnailsAgent bundle ID", "discovery"]
timestamp: 2026-11-07T22:24:58.317770+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 6
confidence: 1
---
# Summary

The build and install succeeded and thumbnail generation works, but the system ThumbnailsAgent is still invoking the old com.atomicgeese.makerlook.Thumbnail plugin instead of the newly enabled com.davec.DXFQuickLook2.Thumbnail. The enable/disable commands did not take effect for the ThumbnailsAgent, so further investigation into plugin registration or stale cached plugin is needed.

## Facts
- Build command completed with "** BUILD SUCCEEDED **"
- Both DXF files generated 1024x1024 thumbnails successfully via /tmp/qlthumb2
- pluginkit enabled com.davec.DXFQuickLook2.Thumbnail and com.davec.DXFQuickLook2.Preview
- pluginkit ignored com.atomicgeese.makerlook.Thumbnail and com.atomicgeese.makerlook.Preview
- log show predicate for ThumbnailsAgent shows only bundleID: com.atomicgeese.makerlook.Thumbnail (count 2)
- com.davec.DXFQuickLook2.Thumbnail does not appear in ThumbnailsAgent logs

## Concepts
- QuickLook plugin registration
- pluginkit enable/disable
- ThumbnailsAgent bundle ID

## Files
- `/Users/davec/Desktop/DXF/QuickLook/DXFQuickLook.xcodeproj`

_Importance: 6 · Confidence: 1_
