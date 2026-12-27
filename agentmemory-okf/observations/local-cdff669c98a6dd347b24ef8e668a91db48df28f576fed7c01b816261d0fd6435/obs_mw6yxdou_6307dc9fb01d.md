---
type: file_edit
title: Use backing-store context size for thumbnail rendering
description: DXFThumbnailProvider now derives canvas size from CGContext instead of requested size
resource: agentmemory://observation/obs_mw6yxdou_6307dc9fb01d
tags: ["QuickLook thumbnail extension", "CGContext backing store", "Swift rendering", "file_edit"]
timestamp: 2026-11-07T22:21:46.251084+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 6
confidence: 1
---
# Summary

The thumbnail provider was changed so rendering uses the actual pixel dimensions of the CGContext supplied by QuickLook. This avoids painting against the requested logical size when the context is already scaled to backing-store pixels.

## Facts
- Modified /Users/davec/Desktop/DXF/QuickLook/ThumbnailExtension/DXFThumbnailProvider.swift
- QLThumbnailReply closure now creates canvas = CGSize(width: ctx.width, height: ctx.height)
- DXFSceneRenderer.render now receives canvas instead of the original requested size
- Comment notes the host provides a backing-store sized context (points multiplied by scale)

## Concepts
- QuickLook thumbnail extension
- CGContext backing store
- Swift rendering

## Files
- `/Users/davec/Desktop/DXF/QuickLook/ThumbnailExtension/DXFThumbnailProvider.swift`

_Importance: 6 · Confidence: 1_
