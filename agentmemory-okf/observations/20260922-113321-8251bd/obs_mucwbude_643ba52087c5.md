---
type: CommandRun
title: Query macOS QuickLook system logs
description: Investigating QuickLook and MakerLook subsystem activity
resource: agentmemory://observation/obs_mucwbude_643ba52087c5
tags: ["macOS system logs", "QuickLook extension", "XPC service", "Thumbnail generation error", "uk.org.marginal.qlvideo", "commandrun"]
timestamp: 2026-09-22T16:36:14.589400+00:00
source: agentmemory
session_id: 20260922_113321_8251bd
importance: 5
confidence: 1
---
# Summary

The agent queried the system logs to diagnose issues with QuickLook. The output reveals a failure in the 'QLVideo Thumbnailer' extension, specifically within the `uk.org.marginal.qlvideo` domain, suggesting an issue with video thumbnail generation.

## Facts
- The command used `log show` with a predicate for "quicklook" and "MakerLook" subsystems.
- Logs show an error from `com.apple.quicklook.ThumbnailsAgent` related to `uk.org.marginal.qlvideo`.
- The failing component is `QLVideo Thumbnailer.appex` located in `/Applications/QuickLook Video.app/`.
- The error occurs within the `QuickLookThumbnailingDaemon` during extension generation.
- Sandbox container path for the extension is `/private/var/root/Library/Containers/com.apple.uk.org.marginal.qlvideo.thumbnailer/Data`.

## Concepts
- macOS system logs
- QuickLook extension
- XPC service
- Thumbnail generation error
- uk.org.marginal.qlvideo

## Files
- `/Applications/QuickLook Video.app/Contents/PlugIns/QLVideo Thumbnailer.appex/Contents/MacOS/QLVideo Thumbnailer`
- `/private/var/root/Library/Containers/com.apple.uk.org.marginal.qlvideo.thumbnailer/Data`

_Importance: 5 · Confidence: 1_
